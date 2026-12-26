# E4 — Follow one FEED command

Read the actual implementation: firmware/core/device.c → sample_source_push → filter_push.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: dotnet test host/PhotoBench.Tests --filter Category=ARM.
Record the command, output and changes for comparison.

Exercise: Add a two-sample vector and calculate raw:filtered:flags; resend the identical sequence.
Review question: Explain why duplicate FEED is replayed and a changed duplicate is rejected.
