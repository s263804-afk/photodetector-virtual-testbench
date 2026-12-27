# Reliability fixes

Three regression tests reproduced two cases in which the runner lost evidence of an interrupted test. All three passed after the fixes.

| Failure | Behaviour after the fix |
| --- | --- |
| The simulator refuses a connection | The CLI writes a [failure report](../reports/evidence/review-refused-report/report.html) with the run outcome. |
| Communication stops during a test | The report retains completed checks, session IDs and the trace up to the interruption. |

Concurrent simulator launches also competed for a shared Renode history file. Each launch now has a separate configuration and history file. See the [host log](../reports/evidence/review-history-race-red.log) and [Renode log](../reports/evidence/review-history-race-renode.log).

The remaining compatibility limit concerns substring matching in the HELLO response. See [verification](../reports/verification.md) for affected inputs and test coverage.
