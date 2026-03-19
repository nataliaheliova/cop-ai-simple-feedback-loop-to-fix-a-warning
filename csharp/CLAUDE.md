# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Educational project for practicing AI feedback loops. The codebase is a simple C# console todo app with **intentional compiler warnings** (CS8618, CS8603, CS0162, CS8604, CS0067, CS0414) that serve as targets for building automated "healing harness" workflows. The goal is to fix warnings one at a time, each in its own PR.

**Do not implement missing features** (priority sorting, soft delete, cloning, etc.) — the commented-out requirements exist only to generate warnings. Fixes should address compiler warnings without changing API contracts or breaking tests.

## Build and Test

```bash
dotnet build TodoApp.slnx --no-incremental   # Build (use --no-incremental to see all warnings)
dotnet test TodoApp.slnx                      # Run all tests
dotnet test TodoApp.slnx --filter "FullyQualifiedName~TodoServiceTests.AddItem"  # Run single test
```

## Architecture

- **TodoApp.slnx** — Modern .NET 10 solution file
- **TodoApp/** — Console app. `Program.cs` (entry point, command loop) → `TodoService.cs` (business logic) → `TodoItem.cs` (data model)
- **TodoApp.Tests/** — xUnit tests verifying API contracts on `TodoService`

No DI framework, no persistence, no external dependencies in the main project. Tests use xUnit 2.9.3.

## Warning-Fixing Workflow

When fixing warnings, follow this process:
1. Run `dotnet build TodoApp.slnx --no-incremental` to identify warnings
2. Fix one warning at a time
3. Run tests to verify nothing broke
4. Confirm the specific warning is gone from build output
5. Review the change for correctness
6. Create a PR for the single fix

Process files for automated harnesses go in `process/`.
