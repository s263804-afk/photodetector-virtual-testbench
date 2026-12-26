# E5 — Convert optical power and analyse noise

Read the actual implementation: host/PhotoBench.Core/Optics/OpticalModel.cs and Analysis/MeasurementAnalysis.cs.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: dotnet test host/PhotoBench.Tests --filter FullyQualifiedName~OpticsTests.
Record the command, output and changes for comparison.

Exercise: Calculate the voltage and code at5microwatts; then generate it and compare.
Review question: Explain responsivity, transimpedance, offset, clipping and n-minus-one standard deviation.
