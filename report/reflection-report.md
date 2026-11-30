# Homework 3 Report: Bug Fixing with Coding Agents

Repository: https://github.com/rachit-k/CS593ASE_HW3 · Branch `hw3-fix-2069`, created from tag `3.1.6`

I started with the graphify skill to build a knowledge graph of the repository. Then, I used Claude Code (Claude Opus 5.5 inside cursor) for the whole assignment.

---

## 1. Repository Understanding and Bug Reproduction

### 1.1 The bug

The issue (https://github.com/pallets/jinja/issues/2069) is about `jinja2.meta.find_undeclared_variables()`, which is supposed to return the variables a caller has to pass into `render()`. For this template it also returns `output`, even though every branch of the `if` sets it:

```jinja
{% if control == 1 %}{% set output = 1 %}
{% elif control == 2 %}{% set output = 2 %}
{% else %}{% set output = 3 %}{% endif %}
{{ output }}
```

| | Result |
| --- | --- |
| Expected | `{'control'}` |
| Observed (3.1.5, 3.1.6) | `{'control', 'output'}` |

Whichever branch runs, `output` is set before it's printed, so the caller never needs to supply it. Reporting it is a false positive.

The issue title blames 3.1.5, but a commenter said plain `if/else` breaks on 3.1.4 too.

After some investigation by me and the agent, we concluded that the bug isn't about `elif`, and 3.1.5 didn't create it. It shows up whenever every path through an `if` that has an `else` assigns the name. 3.1.5 only broke the `elif` form, which 3.1.4 happened to get right. The opposite case matters just as much: when some path skips the assignment, reporting the name is correct, so a fix can't just ignore assignments inside conditionals.

### 1.2 Relevant components in the repository

I used `/graphify` on the repo (which created around 2,800 nodes) and instructed the agent to use it to find the relevant sections. It followed the call and inheritance edges from `find_undeclared_variables` down to `branch_update`. After that it only needed to read these three files.

`find_undeclared_variables()` doesn't inspect templates itself. It compiles the template with Jinja's compiler, throws away the generated code, and returns every variable the compiler decided to fetch from the render context.

- `meta.py` holds `TrackingCodeGenerator`, a `CodeGenerator` subclass. Its `enter_frame()` collects every symbol whose load action is `resolve` ("look it up in the context"). That set is what the function returns.
- `compiler.py` builds a `Frame` for each scope: the template body, a `for` loop, a macro. For the issue's template the generated code opens with `l_0_output = resolve('output')`, so the extra lookup is the compiler's own decision and `meta.py` is just reporting it.
- `idtracking.py` decides those load actions. `FrameSymbolVisitor.visit_If()` analyzes each branch of an `if`, and `Symbols.branch_update()` merges the results back into the enclosing scope.


### 1.3 Tests for reproducing the bug

The agent added two tests to the existing `TestMeta` class in `tests/test_api.py`, where the other `find_undeclared_variables` tests already live. They use the suite's `env` fixture and follow the existing test's style.

| Test | Template | What it checks | Why it is there |
| --- | --- | --- | --- |
| `test_find_undeclared_variables_set_in_if_elif_else` | `if / elif / else` on `control`, each branch sets `output` | The result is exactly `{'control'}` | The scenario from the issue |
| `test_find_undeclared_variables_set_in_if_else` | `if control / else`, both branches set `output` | The result is exactly `{'control'}` | Shows it isn't specific to `elif`; fails on 3.1.4 too |

Both tests assert that the result *equals* `{'control'}`, not just that `'output'` is missing. That way each one checks two things: the always-assigned variable is gone, and the variable used in the condition is still there. A "fix" that dropped every variable near an `if` would still fail.

### 1.4 How to reproduce

The branch was created with `git switch -c hw3-fix-2069 3.1.6`. Commit `df1f79a6` ("Part 1") has the new tests on top of unmodified 3.1.6 source, so that's where the original failure shows:

```bash
git clone https://github.com/rachit-k/CS593ASE_HW3.git && cd CS593ASE_HW3
python3.12 -m venv .venv
.venv/bin/pip install -r requirements/tests.txt -e .
git checkout df1f79a6                    # Jinja 3.1.6 source + the reproduction tests
.venv/bin/python -m pytest tests/test_api.py::TestMeta -v
git switch hw3-fix-2069                  # back to the fixed version
```

Both new tests fail and the rest pass:

![The two reproduction tests failing on Jinja 3.1.6](images/FailingTests.png)


## 2. Bug Localization and Root Cause Analysis

### 2.1 How the agent investigated

The agent worked through three hypotheses and tested them.

| Hypothesis | How it was tested | Result |
| --- | --- | --- |
| The extra name comes from the compiler's symbol table, not from `meta.py` | Wrapped `Symbols.branch_update` to print each branch's stores and loads and the merged result (`report/scripts/root_cause_diagnostics.py`) | Confirmed: every branch says `undefined`, the merge outputs `resolve` |
| 3.1.5 removed a correct check, so restoring it fixes the bug | Found `66587ce9` in the 3.1.4 → 3.1.5 history of `idtracking.py`, swapped the 3.1.4 function into 3.1.6 at runtime and ran the tests (`report/scripts/revert_314_check.py`) | Rejected: the issue's test passes, but the `if/else` test still fails and the read-before-set test breaks again |
| The way Jinja splits an `if` into branches is itself wrong, so "assigned in every branch" was miscounted even in 3.1.4 | Inspected how the parser stores `elif`s, rendered a template with two `elif`s on 3.1.4 and 3.1.6 | Confirmed: 3.1.4 renders `''` instead of the context value (explained in 2.2) |

The second hypothesis seemed the most plausible at first. The issue blames 3.1.5, and a revert looks like a quick fix. The agent swapped the old function in and ran the tests before suggesting anything. But that wasn't it. The revert broke an existing test, `test_load_parameter_when_set_in_all_if_branches`, which I'll call the **read-before-set test**. Its template sets a variable in every branch of an `if`, but the first branch reads the variable (`{{ a.b }}`) before setting it, so that read has to use the value passed to `render()`. Jinja 3.1.4 crashed on it with `UndefinedError`. That crash (Jinja issue #1253) is what the 3.1.5 change fixed, and the fix is what caused #2069.

### 2.2 Root cause

The bug isn't in `meta.py`, which reports exactly what the compiler decided. The wrong decision happens in `Symbols.branch_update()` (`src/jinja2/idtracking.py`, L123–145). That function merges the symbol tables of an `if` statement's branches back into the surrounding scope. In 3.1.6 it marks every name assigned in any branch as `resolve` and never checks whether every path assigns the name before reading it.

```python
def branch_update(self, branch_symbols):          # idtracking.py, 3.1.6
    stores = set()
    for branch in branch_symbols:
        stores.update(branch.stores)              # names assigned in ANY branch
    stores.difference_update(self.stores)         # ...that weren't defined before the if
    for sym in branch_symbols:
        self.refs.update(sym.refs)
        self.loads.update(sym.loads)              # per-branch loads: last branch wins
        self.stores.update(sym.stores)
    for name in stores:                           # every such name ->
        ...                                       #   alias (if an outer scope has it)
        self.loads[target] = (VAR_LOAD_RESOLVE, name)   # or resolve
```

For each `resolve`, the compiler emits a context lookup like `l_0_output = resolve('output')`, and `meta.py` reports it. Rendering is fine, because every branch overwrites the value before it's printed; the lookup is just wasted. That's probably why nobody noticed until someone called `find_undeclared_variables()`.

A tempting fix is to put back what 3.1.4 did. 3.1.4 skipped names stored in all branches, and commit `66587ce9` ("Fix bug where set would sometimes fail within if") removed that shortcut. But the old rule was wrong in three separate ways:

1. **The last branch won.** Each branch already knows whether it reads the name before assigning it, but the merge let a later branch overwrite an earlier one's answer. In the read-before-set test, the `else` branch hid the first branch's read, and rendering crashed. 3.1.5 fixed that crash by always choosing `resolve`, which is what caused #2069.
2. **There were always exactly three branches:** the body, all `elif`s lumped together, and the `else`. A plain `if/else` got an empty `elif` branch that looked like a path assigning nothing, so `if/else` already failed on 3.1.4.
3. **All `elif`s were treated as one branch.** An assignment in the first `elif` could hide a later `elif` that assigns nothing. On 3.1.4 that made a template print `''` instead of the caller's value.

Put simply, the symbol tracker has no way to say "every path through this `if` assigns the name before anyone reads it." 3.1.5 replaced a check that was wrong in both directions with the safest possible answer, `resolve`, and `meta` reports it faithfully.

Now intuitively, we know that the fix should be something like this: A name assigned inside an `if` can be left out only if every real path assigns it (the body, each `elif` on its own, and an `else` that actually exists) and no path reads it first.


## 3. Patch Implementation and Validation

### 3.1 The patch

The logic change is entirely in `src/jinja2/idtracking.py` in the following two functions. Once the symbol table is right, both `find_undeclared_variables()` and the generated code follow from it.

1. `FrameSymbolVisitor.visit_If` now treats every possible path through the `if` as its own branch: the body, each `elif` separately (with its own test), and the `else`. If there is no `else`, it adds an empty branch, because "no condition matched" is also a path, and nothing gets assigned on it. Because the list matches the real paths, any number of `elif`s and any nesting work, including inside loops and macros.

2. `Symbols.branch_update` now checks whether every one of those branches assigns the name before reading it. If they all do, the name is left as `undefined` and no context lookup is generated. If any branch doesn't, the name falls back to `resolve` as before. That covers a branch that never assigns it (including a missing `else`), one that reads it first (as in the read-before-set test, or a read in an `elif` test), and a nested `if` that only sometimes assigns it. Unlike the 3.1.4 rule, this asks every branch for its own answer instead of counting stores or trusting whichever branch was merged last. It works the same for every way of assigning a name (`set`, `set` blocks, tuple unpacking, macros, imports), and names visible from an outer scope still become `alias`.

### 3.2 How the agent produced the patch

The agent wrote the patch straight from the details discussed in Part 2. It showed that all the test cases it wrote earlier passed, and all the existing regression tests pass too. I then asked it to produce more relevant tests. It tried 13 more templates the tests didn't cover yet and checked both the `meta` result and the rendered output: a read in an `elif` test, a read before the `if`, a read before the assignment in the `else`, `is defined`, `include`, an outer variable in a `for` loop, async rendering. All 13 came out right. Then it ran the new tests against unpatched 3.1.6 and against 3.1.4 to show they can tell a correct fix from a wrong one.

### 3.3 Test results

The agent added 22 tests in three places: 15 cases checking what `find_undeclared_variables()` returns (`tests/test_api.py`), 5 checking that rendering still uses the context value when it should (`tests/test_core_tags.py`), and 2 checking the symbol table directly (`tests/test_idtracking.py`). They come in two kinds:

- **Bug cases:** a name assigned on every path, which must not be reported. These fail before the patch and pass after.
- **Guard cases:** a name some path doesn't assign, or reads first, which must still be reported. These pass both before and after, so a fix that hides too much would fail them.

On unmodified 3.1.6, exactly the bug cases fail: both reproduction tests, 8 of the 15 `meta` cases and 1 of the 2 symbol-table tests, while every guard passes. With the patch, all of them pass. As an extra check, the agent ran the same tests against 3.1.4, whose rule was wrong in the other direction. There, guards fail (for example an `elif` that skips the assignment) and so does the existing read-before-set test, so the tests reject a revert to the old rule as well.

**Regression tests.** The full suite went from 2 failed, 909 passed at the Part 1 commit (the two failures being the reproduction tests) to 933 passed after the patch, so none of the existing 909 tests broke. These existing tests exercise the code the patch changes most directly:

| Existing tests | Why they're relevant | Before | After |
| --- | --- | --- | --- |
| `tests/test_idtracking.py` (5) | Unit tests for the symbol tracker itself, including the three `if`-branching tests that expect `resolve` when there is no `else` | pass | pass |
| `tests/test_regression.py` (54) | Past compiler and scoping bugs, including the read-before-set test (`test_load_parameter_when_set_in_all_if_branches`), which a revert to 3.1.4 breaks | pass | pass |
| `tests/test_core_tags.py` (63) | `if`, `for`, `set`, `with` and macro scoping, including `test_elif_deep` (an `if` with 999 `elif`s, plus an `else`, now analyzed as 1,001 separate branches) | pass | pass |
| `tests/test_async.py` (76) | The async code generator, which uses the same symbol tables | pass | pass |

To check it yourself after the setup in Section 1.4:

```bash
.venv/bin/python -m pytest -q        # 933 passed

# the same new tests against untouched 3.1.6 source: 11 failed, 28 passed
mkdir -p /tmp/j3.1.6 && git archive 3.1.6 src | tar -x -C /tmp/j3.1.6
PYTHONPATH=/tmp/j3.1.6/src .venv/bin/python -m pytest -q tests/test_api.py::TestMeta \
    tests/test_core_tags.py::TestIfCondition tests/test_idtracking.py
```

### 3.4 Remaining limitations

1. **A variable set and used only inside one branch is still reported.** In `{% if x %}{% set y = 1 %}{{ y }}{% endif %}`, `y` never comes from the context, but it is still reported, because `y` is unset after the `if` when `x` is false. Jinja doesn't check whether anything after the `if` reads `y`, so it plays safe; fixing that would need a new "is it used later?" analysis, which is beyond this issue.
2. **The result can still include variables that are never actually used.** `find_undeclared_variables()` can't know which branch will run, so it lists every variable that *some* path could read, e.g. `z` in `{% if false %}{{ z }}{% endif %}`. This is intended behavior; the patch only removes variables that are certainly assigned before being read.


## 4. Reflection on Coding Agent Performance

### 4.1 What it did well

Initially, it took some time to graphify the repo, but once it did, it was very good in answering any questions regarding the repository. Of course, from previous parts, we know that it is good at producing code, especially if given concrete steps. Since we had a nice starting point of what was failing and some experience of other users of what was not failing (I discussed in previous homeworks that this is very important for agents' performance in bug fixing - concretising the boundary of what works and what doesn't), it was quick in finding the bug, suggesting the tests, and then fixing it.

Also, instead of asking it to build it at once, I instructed it step by step and checked the work along the way (similar to how a person would do this and how the assignment instructs) instead of giving it the whole assignment and saying "finish it".

### 4.2 Where it struggled

- It sometimes wrote results down without checking them. I had to explicitly ask for proof and ask it to run things to confirm that what the agent was claiming is true. For example, when it added a command to the report for demonstrating a limitation, it wrote the expected output from an earlier, different run; only when I asked it to make the example runnable did it run the command and find that the output had a line it had left out.
- It triggered a failed release run on GitHub. So that the README's comparison commands would work in a fresh clone, the agent pushed the release tags `3.1.4`, `3.1.5` and `3.1.6` to my repo, without checking what a tag push would set off. Jinja ships its maintainers' release workflow (`.github/workflows/publish.yaml`), which runs on any tag push. So GitHub built Jinja and tried to upload it to PyPI as `Jinja2`. PyPI refused with `invalid-publisher`, because only the Pallets repository may publish that project.

  ![The agent explaining the failed Publish run](images/GithubRun.png)

- An inherited nightly workflow failed every day. This is a separate problem with a different cause. `lock.yaml` is the maintainers' bot that locks old closed issues, scheduled for midnight UTC. It started running as soon as the first push put it on my default branch, because a repo that receives Jinja's history this way is not a GitHub fork, so its scheduled workflows aren't disabled. Its pinned action, `dessant/lock-threads` v5.0.1, rejects any access token longer than 100 characters. The token GitHub now issues to workflows is longer, so every run stopped with `"github-token" length must be less than or equal to 100 characters long`.

  ![The agent tracing the daily failure emails and removing the workflows](images/DailyRun1.png)

  *The agent traces the daily emails to `lock.yaml` (not the Publish workflow) and deletes both inherited workflows.*

  ![The agent explaining why the lock workflow failed](images/DailyRun2.png)

  *Asked why it failed, the agent finds the token-length error and explains that pushing Jinja's history into a new repo is what made the workflow run.*

### 4.3 How much I intervened

Not too much intervention, more of just step by step explanation and walkthrough. Over the whole session I sent around 30 prompts.

### 4.4 What this says about coding agents

It was very helpful with code and debugging. It still needed someone to check its output and verify each step. The code was backed by tests, and the tests were backed by runs against three versions. Side effects outside the code were a blind spot though. Pushing the tags looked like a small git operation, and the agent never checked what it would set off on GitHub. My takeaway is that you can trust an agent about as far as its claims trace back to something it ran. Everything else needs a person to read and confirm it.
