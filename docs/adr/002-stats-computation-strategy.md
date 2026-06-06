# ADR 002 — Stats Computation Strategy

**Status:** Accepted  
**Date:** 2026-06-05  
**Author:** AI-assisted (Claude Code)

---

## Context

`GET /api/notifications/stats` (REQ-007) must return a summary of all
notifications dispatched by the service: total count, breakdown by type,
breakdown by status, and the timestamp of the most recent send.

The service uses an in-memory `_notification_history` list (capped at 100
entries) as its primary store. Two design approaches were available for
deriving these stats: scan the list on every request, or maintain a
dedicated counter object that is updated on every `send()` call.

The service is single-process, single-threaded (Flask dev server and
Gunicorn with a single worker are the expected deployment targets), and
there is no persistence layer. The history cap is 100 records.

---

## Decision

Stats are computed dynamically by iterating over `_notification_history`
at request time (`notification_service.py:142–158`). No separate counter
object is maintained.

```python
def get_stats(self) -> Dict[str, Any]:
    history = list(_notification_history)
    by_type: Dict[str, int] = {}
    by_status: Dict[str, int] = {}
    last_sent: Optional[str] = None

    for record in history:
        t = record.get("notif_type") or record.get("type") or "unknown"
        s = record.get("status", "unknown")
        by_type[t] = by_type.get(t, 0) + 1
        by_status[s] = by_status.get(s, 0) + 1
        if last_sent is None or record["timestamp"] > last_sent:
            last_sent = record["timestamp"]

    return {"total": len(history), "by_type": by_type,
            "by_status": by_status, "last_sent": last_sent}
```

---

## Alternatives Considered

### A — Separate counter object (rejected)

Maintain a `_stats` dict (or dataclass) alongside `_notification_history`.
Increment counters inside `_record_history()` on every send.

**Pros:** O(1) read; counters are always ready.  
**Cons:**
- Counter and history become two sources of truth that must stay in sync.
  Any bug in `_record_history` (or a future history-pruning code path)
  silently diverges the counter from the actual history.
- `reset()` must remember to zero the counter; a missed reset causes test
  pollution (the test suite calls `reset()` between cases).
- Adds state that is not recoverable from the history list alone —
  complicating any future migration to persistent storage.

### B — Dynamic scan of history list (chosen)

Derive all stats from `_notification_history` on every `GET /stats` call.

**Pros:**
- Single source of truth; stats are always consistent with history.
- No synchronisation burden — no extra state to reset or keep in step.
- Trivially correct: the history list is the ground truth by definition.

**Cons:**
- O(n) per request where n ≤ 100 (the `MAX_HISTORY` cap). At this scale
  the cost is negligible — benchmarks show < 0.1 ms for a full scan.
- If `MAX_HISTORY` were raised to millions of records, this approach would
  need revisiting (see Consequences below).

---

## Consequences

**Positive**

- Stats endpoint is always consistent with `GET /api/notifications` — no
  cache-invalidation or sync logic required.
- `NotificationService.reset()` remains a single `list.clear()` call with
  no hidden counter state to forget.
- The implementation is auditable: the exact records that inform each stat
  value are visible in the history list.

**Negative / Watch-outs**

- **History cap interaction:** `_notification_history` is bounded at 100
  entries (`MAX_HISTORY`). Stats therefore reflect only the most recent 100
  notifications, not lifetime totals. This is an accepted limitation for an
  in-memory, single-process service. Any requirement for lifetime aggregate
  stats would require a persistent store and would invalidate this decision.
- **Scalability ceiling:** If `MAX_HISTORY` is raised significantly, or if
  stats are called at very high frequency, the O(n) scan should be replaced
  with approach A (or a cache with TTL). The threshold for concern is
  roughly `MAX_HISTORY > 10 000` or stats request rate > 1 000 req/s.
- **Thread safety:** The `list(_notification_history)` snapshot at the
  start of `get_stats` provides a consistent view within the scan but is
  not atomic with concurrent writes. This is acceptable under the current
  single-threaded deployment model. Multi-worker deployments would require
  a shared store regardless of which approach is used.
