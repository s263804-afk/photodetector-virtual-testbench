# E6 — Recover without inventing outcomes

Read the actual implementation: host/PhotoBench.Core/Session/DeviceSession.cs and Diagnostics/CommunicationChecks.cs.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: dotnet test host/PhotoBench.Tests --filter FullyQualifiedName~SessionTests.
Record the command, output and changes for comparison.

Exercise: Change the unit-test timeout and inspect identical retry bytes in the trace; restore it afterwards.
Review question: Explain why a connected socket does not prove a live application session. What is indeterminate?
