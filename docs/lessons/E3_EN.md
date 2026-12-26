# E3 — Parse a byte stream

Read the actual implementation: firmware/core/protocol.c and host/PhotoBench.Core/Protocol/FrameCodec.cs.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: dotnet test host/PhotoBench.Tests --filter FullyQualifiedName~ProtocolTests.
Record the command, output and changes for comparison.

Exercise: Corrupt one CRC nibble in a copied fixture; predict the counter and whether sequence advances.
Review question: Explain frame, fragment, checksum, discard and resynchronise using actual bytes.
