`dotnet` CLI Error Reproduction
===============================

This repository demonstrates the problem that `dotnet list package` produces
error message `Sequence contains no matching element` for projects targeting
netcoreapp3.1 and referencing Microsoft.NET.Test.Sdk 18.

The error is reproduced in a [GitHub
Action](https://github.com/kevinoid/DotnetCliNoMatchingElementRepro/actions).
