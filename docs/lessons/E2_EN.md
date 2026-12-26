# E2 — Trace an integer moving average

Read the actual implementation: firmware/core/filter.c and firmware/tests/test_filter.c.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: scripts/build-host-c.ps1.
Record the command, output and changes for comparison.

Exercise: Replace the first three samples with100,300,500; calculate startup outputs before running.
Review question: Describe the ring buffer, running sum and floor division. Why can uint32 hold16 full-scale samples?
