---
name: debug-systematically
description: "Investigate a reproducible bug, flaky behavior, crash, or regression by testing hypotheses and verifying a fix."
---

Record the expected and observed behavior, environment, and smallest useful reproduction. Prefer checks that distinguish between the leading hypotheses. Keep observation and inference separate. Once a cause is established, change the smallest relevant behavior and rerun the original reproduction plus the closest regression check. If blocked, state the missing evidence and the next discriminating check.
