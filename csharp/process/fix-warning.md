# Fix Warning Process

## Design Principles

- **Code must be unit testable.** Every fix must keep testability as a primary design constraint. Avoid tight coupling, favor dependency injection, keep methods focused. If a fix reduces testability, it's not a good fix.
- **Never change behaviour.** Fixes must only suppress the compiler warning. The runtime behaviour of the program must remain identical before and after the fix. This means:
  - No new branches, guard clauses, early returns, or conditional logic that does not already exist.
  - No altered control flow — the same code paths must execute in the same order for the same inputs.
  - No functional changes and no new features.
  - Existing tests must continue to pass with identical semantics.
  - Prefer the most minimal, localised change possible (e.g. type annotations, null-forgiving operators, default values) over restructuring code.
- **Learn from negative feedback.** Whenever the user rejects a plan or gives negative feedback at any step, remember the reason within this conversation's context so the same mistake is not repeated in subsequent iterations or steps.

## Workflow

### Step 1: Plan

1. Identify the specific warning to fix (e.g. CS8618 in TodoItem.cs line 5). Only one warning per run.
2. Analyse the warning — understand what the compiler is complaining about and why.
3. Think about possible fixes, considering the design principles above.
4. **Behaviour check:** Before proceeding, verify the proposed fix does not introduce new branches, guard clauses, early returns, or any change in control flow. If it does, discard it and find a more minimal fix.
5. Write an implementation plan.
6. Proceed to Step 2.

### Step 2: Implement and Build

1. Implement the fix according to the plan.
2. Run `dotnet build TodoApp.slnx --no-incremental`.
3. If the build succeeds:
   a. Verify the target warning no longer appears in the build output.
   b. Verify no new warnings were introduced.
   c. If both checks pass, proceed to Step 3.
   d. If the target warning is still present or new warnings appeared, treat as a build failure (see step 4).
4. If the build fails:
   a. Analyse the failure.
   b. If the fix is straightforward (e.g. a typo, missing semicolon, obvious one-liner), fix it and rebuild.
   c. If the fix is **not** straightforward, **go back to Step 1** — revise the implementation plan and try again.

### Step 3: Run Tests

1. Run `dotnet test TodoApp.slnx`.
2. If all tests pass, proceed to Step 4.
3. If any tests fail:
   a. Analyse the failure.
   b. Go back to Step 1 — revise the plan to address the test failure and try again.

### Step 4: Commit and PR

1. If on the main/master branch, create a new branch named after the warning being fixed.
2. Commit the changes.
3. Push the branch to the remote.
4. Create a PR.
5. Switch back to the main/master branch.
