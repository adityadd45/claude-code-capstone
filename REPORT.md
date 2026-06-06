# Capstone Reflection Report

## 1. Most Important Change to Claude's Generated Code

The most important change was hardening `get_stats()` to handle history records where the `notif_type` field is `None` or missing. Claude's initial implementation accessed `record["type"]` directly, which would raise a `KeyError` on any corrupted or partially-written record. The fix — `record.get("notif_type") or record.get("type") or "unknown"` — is a small change in source but a large change in reliability: a stats endpoint that crashes on malformed data is worse than no stats endpoint at all. This was important enough to warrant its own regression class (`TestStatsResilience`) and an Architecture Decision Record documenting why a defensive fallback was chosen over failing loudly.

## 2. What Writing the YAML Spec Before Coding Changed

Writing `feature_spec.yaml` before touching any implementation file forced every requirement — retry counts, valid notification types, history caps, audit fields — to be expressed as a testable contract rather than an assumption buried in code. It meant Claude's first code generation pass had a precise target: the spec acted as a shared language between the prompt and the implementation, so review became "does this match the spec?" rather than "does this seem right?". Test IDs like REQ-001 through REQ-007 could then be woven through source files, tests, and CI in a traceable line from requirement to coverage report. Without the spec, the same features would likely have been built, but verifying completeness would have required reading all the code rather than diffing against a checklist.

## 3. Most-Used Technique Today

The technique used most heavily today was **iterative verification** — running `pytest` and `flake8` after every discrete change rather than batching work and testing at the end. Each new class (`TestREQ007Stats`, `TestStatsResilience`) was confirmed green before moving to the next task, which meant failures were always attributable to the most recent edit. This also revealed the pre-existing coverage gap when unit tests were run in isolation (68% without integration tests), which was important context to surface rather than hide. The discipline of small, confirmed steps is what made it safe to add tests alongside new code without worrying about cascading failures obscuring the root cause.

## 4. What I Would Do Differently With 30 More Minutes

With 30 more minutes I would add a `last_sent` assertion to the integration test for `/api/notifications/stats` — currently the integration suite checks the key exists but not that it holds a valid ISO timestamp after a send, which is a gap between the unit and integration layers. I would also add a `pytest.ini` or `setup.cfg` entry to pin `asyncio_mode` and silence the `pytest-asyncio` deprecation warning that appears on every test run, since warnings in CI output erode confidence in a clean build. Finally, I would revisit the `MAX_HISTORY = 100` cap and add an explicit test that the 101st record evicts the first, because the eviction logic (`_notification_history.pop(0)`) is correct today but has no regression test protecting it from a future refactor.
