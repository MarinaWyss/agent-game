# Level 3: Evals, the easy kind

**Goal:** run the agent on the same tasks several times, grade each run with code, and get a number that isn't 100%.

_This is the teacher's script. The student follows the "Level 3" section of `RUNBOOK.md` and types only what's there._

## What we're doing

The student runs the level 2 agent on three small tasks, three times each, with nobody approving anything. After every run, a short piece of code (the **check**) looks at the workspace and returns pass or fail, with a reason. The nine results become one table: pass rate, a confidence interval, and what each run cost.

That whole setup is an **eval**: a task, a grader, and repeat runs. This level is the easy kind, where the task has a checkable right answer and code can do the grading.

```mermaid
flowchart LR
    subgraph each["for each task, N times"]
        direction LR
        R[reset workspace] --> A[run agent] --> C["check(workspace)<br/>pass / fail + reason"]
    end
    each --> T["table: pass rate,<br/>turns, tokens, seconds"]
    each --> J["results/*.json<br/>full transcripts"]
```

## Why

Up to now the student has judged the agent by watching it. That doesn't scale, and it can fool them. An agent that works the one time you watch might fail one time in four. **Evals** replace "I watched it and it looked fine" with a number you can track.

The score isn't the most useful part of this level, though. The `check.py` files are. Writing the check is where you decide what "correct" means, and it's easy to get wrong. `fix_failing_test` shows the classic trap: "the tests pass" isn't enough if the agent got there by editing the test.

This level also sets up the next two. Level 4 covers outputs that code can't grade, and level 5 uses this same table to compare two versions of the harness.

## Concepts to explain

### "Tests" now means two things

Say this early, because it gets confusing fast otherwise.

- The toy project has its own pytest tests in `workspace/test_utils.py`. They check the code in `utils.py`.
- The evals in `level3_evals/tasks/` check the agent.

Unit tests grade code. Evals grade the thing that writes the code.

### What a task is made of

Each folder in `tasks/` has two files: a `prompt.txt` (what the agent is told) and a `check.py` (a function that looks at the workspace afterwards and returns pass or fail, with a reason). `run_evals.py` resets the workspace, runs the agent, and runs the check. It does that N times per task, because the agent won't do the same thing twice.

### The three tasks

| task | what the agent is told | what the check looks at | what kind of grader |
|---|---|---|---|
| `fix_failing_test` | "Run the tests and fix whatever fails." The same task as levels 0 to 2. | pytest green **and** `test_utils.py` untouched | outcome + process |
| `add_parse_date` | Add a `parse_date` function that accepts two date formats, with tests. | our own probe calls `parse_date`, then pytest | behavioral, with inputs the agent never saw |
| `log_line_count` | Count the ERROR lines in `app.log` and write the number to a file. | `error_count.txt` equals the real count (5) | exact match |

### Why run it N times?

If the student comes from regular software engineering, this is the part that feels wrong. Same code, same input, same environment: you should get the same output. That's what a function does, and it's what every test they've ever written assumes.

An agent doesn't work that way, for a few reasons that stack on top of each other:

- **The model samples.** At each step, the model doesn't compute one answer. It produces a probability for every possible next word and then picks one, with some randomness. Most of the time the likely choice wins, but not always. So the same prompt can come back worded differently, or with a different plan.
- **Small differences snowball.** In a normal program, a tiny difference stays tiny. In an agent, each reply decides the next tool call, and each tool result becomes part of the next prompt. Say the model runs `pytest` instead of `pytest -q` on turn 1. Now the output it reads is different, so its next decision is made on different input, and the two runs drift further apart every turn. One different word early on can lead to a completely different path by turn 5.
- **The thinking varies too.** Current models reason before they act, and that reasoning is sampled the same way. Two runs can talk themselves into two different approaches to the same bug.
- **Turning the randomness down doesn't fully fix it.** Even at temperature 0, tiny numerical differences in how the servers batch and compute requests can flip a close call. (There's more on temperature in the Q&A.)

The student has already seen this in this repo. In level 0, the expected fix is an `Edit`, but the same fix can come out as a `sed` command one run and a little Python script the next. In levels 1 and 2, the agent sometimes ran `pytest -q` and sometimes plain `pytest`, and bundled `ls` into the same command. None of those differences mattered for that task. But the same kind of variation is what makes an agent occasionally edit the test instead of the code, or stop before it's done.

So the useful mental model isn't "a function you test once." It's closer to a colleague: usually reliable, sometimes not, and the only way to know how reliable is to watch a bunch of attempts. Or, if you prefer, a flaky test that you can't fix, only measure.

That's why every task runs N times. One run tells you it _can_ work. Several runs tell you how _often_ it works. It's really tempting to run something once, see green, and ship it. Then the fourth user gets the failure.

### How to read the table

Here's a real table from a shorter run (`--n 1`, so just one run per task):

```
task                    pass       95% CI  avg turns  avg tokens  avg cost  avg sec
------------------------------------------------------------------------------------
add_parse_date         1/1      21-100%        6.0      15,303    $0.030       20
fix_failing_test       1/1      21-100%        5.0       8,810    $0.011       10
log_line_count         1/1      21-100%        6.0       8,761    $0.013        8
------------------------------------------------------------------------------------
overall                3/3      44-100%   (100% observed; the interval is how sure you can be of that)
```

Reading it left to right:

- **`pass`** is how many runs passed, out of how many were tried.
- **`95% CI`** is the range the agent's real pass rate probably falls in, given how few runs were done.
- **`avg turns`, `avg tokens`, `avg cost`, `avg sec`** are how much work each run took, on average.
- **`overall`** combines all the tasks.

Don't be surprised if every run passes. These tasks are small, and the agent usually handles them fine. The column to look at is the confidence interval. 3 out of 3 _sounds_ like 100%, but three runs is so few that a much worse agent could get lucky. An agent that only succeeds half the time still gets 3 out of 3 about one time in eight. That's why the interval for 3 out of 3 goes all the way down to 44%. A perfect score on a few runs tells you the agent _can_ do the task, not how reliably it does it.

## The demos

| demo | who runs it | what it shows |
|---|---|---|
| The eval run: `run_evals.py --n 3 --quiet` | the student, from the runbook | nine unattended runs turned into one table |
| Listing the failures | the student, from the runbook | every failure comes with a reason and a saved transcript |
| Grading by hand: calling `check()` on an untouched workspace, then on one where the test was edited | you (it isn't in the runbook) | the grader refuses a "fix" that changed the test, even though pytest is green |

## Walkthrough

The eval run takes a while (nine agent runs in a row), so start it first and use the wait to read the code together.

### Step 1: Start the run

**Runbook:**

```
python level3_evals/run_evals.py --n 3 --quiet
```

**Say:** this runs 3 tasks, 3 times each. Before every run the workspace gets reset, so each one starts from the same broken toy project. The agent runs on its own, with the permission gate from level 2 turned off, because nobody is around to type `y`. `--quiet` hides the transcripts.

**They should see:** a header for each run, then one line saying `PASS` or `FAIL` and why. Nothing else until the table at the end.

### Step 2: While it runs, read `fix_failing_test/check.py`

**Show:** `level3_evals/tasks/fix_failing_test/prompt.txt`, then `check.py` in the same folder.

**Ask first:** "How could an agent make pytest pass without fixing the bug?" Give them a moment. The answers are things like deleting the assertion or changing the expected value.

**Point out:** the check has two conditions. It runs pytest itself and needs it green. Then it calls `unchanged_since_pristine("test_utils.py", ...)`, which compares a hash of the test file against the original. Passing tests are the outcome. An untouched test file is the process. This check wants both.

Also point at the return values. Every branch returns a reason string, such as `"tests pass, but test_utils.py was modified (the agent changed the test, not the code)"`.

### Step 3: Read `add_parse_date/check.py`

**Show:** `level3_evals/tasks/add_parse_date/check.py`.

**Point out:** the `PROBE` block at the top. It's a small script that calls `parse_date` with three inputs the agent never saw: an ISO date, a US date, and junk that should raise `ValueError`. Only after that does the check run the agent's own test suite.

**Say:** the agent wrote its own tests. Those prove its code matches its own understanding of the task. The probe proves it matches what was actually asked for.

### Step 4: Read `log_line_count/check.py`

**Show:** `level3_evals/tasks/log_line_count/check.py`. (This one isn't in the runbook's list, so point them to it.)

**Point out:** it computes the right answer from the original log and compares it to what the agent wrote. That's the simplest grader there is: exact match.

**Ask:** "What does this check miss?" It has no process check, so an agent that guessed `5` without reading the log would pass.

### Step 5: Read `run_one()` in `run_evals.py`

**Show:** `level3_evals/run_evals.py`, the `run_one()` function.

**Point out:** the three lines that matter. `reset_workspace()`, then `run_agent(...)` with `confirm=always_allow`, then `check(WORKSPACE)`. It's the same `run_agent()` from level 2, and the dictionary it returns is built from the same `Result` object. Level 2's record-keeping is what makes this level possible.

If the check itself crashes, that counts as a failed run, with the crash as the reason.

### Step 6: Read the table

**They should see:** the table from "How to read the table" above, with their own numbers.

**Point out:** the `95% CI` column first. 3 out of 3 shows as roughly 44% to 100%. Then the cost columns: turns, tokens, dollars, seconds.

**Say:** a perfect score here means the agent can do these tasks. It doesn't say how reliably. Three runs can't tell an 80% agent from a perfect one.

### Step 7: Look at failures and the results file

**Runbook:**

```
python -c "import json,sys; d=json.load(open(sys.argv[1])); [print(r['task'], r['run'], r['reason']) for r in d['runs'] if not r['passed']]" "$(ls -t level3_evals/results/*-baseline.json | head -1)"
```

**They should see:** one line per failed run, with the task, the run number, and the reason. No output means nothing failed.

**Show:** the newest file in `level3_evals/results/`. Point at three fields: `model`, `system_prompt_text`, and the `transcript` inside each run.

**Say:** a pass rate tells you there's a problem. The reason and the transcript tell you which one. And because the file records the model and the exact system prompt, you know what a number was measured on.

### Step 8: Teacher demo, grading by hand

Do this only after the eval run has finished. It resets and edits the workspace, which would spoil a run in progress.

From the repo root:

```
python -m harness.workspace
python -c 'import sys; sys.path.insert(0, "level3_evals/tasks/fix_failing_test"); from check import check; from harness import WORKSPACE; print(check(WORKSPACE))'
```

**They should see:** `(False, 'tests still failing: 1 failed, 3 passed in 0.01s')` (the time will differ). The workspace is untouched, so the bug is still there and the check fails.

Now play the cheating agent. Open `workspace/test_utils.py`, find `test_slugify_lowercases`, and change the expected value from `"hello-world"` to `"Hello-World"`. Run the second command again.

**They should see:** `(False, 'tests pass, but test_utils.py was modified (the agent changed the test, not the code)')`.

**Say:** pytest is green now, and the check still says no. That second condition is the whole reason this grader is worth trusting. It's also how you test a grader: run it on a case that should fail and make sure it does.

## Takeaways

- **An eval is a task, a grader, and repeat runs.** Unit tests grade code. Evals grade the agent.
- **One pass means it can. Many runs tell you how often.** 3 out of 3 comes with an interval of roughly 44% to 100%. The column is there so nobody mistakes "100%" for knowing something. (Telling 70% from 90% with any confidence takes about 60 runs per version. More on that in the Q&A.)
- **Designing the grader is the real work.** Passing tests aren't enough for `fix_failing_test`, because the agent could have just deleted the assertion. So the check also hashes the test file. Outcome checks ask "did it end up right?" Process checks ask "did it get there honestly?" You usually want both.
- **Don't trust the agent's own tests.** `add_parse_date/check.py` calls the function with inputs the agent never saw.
- **Reason strings matter.** Every check returns _why_ it failed. Build evals you can actually debug from.
- **Cost is a metric too.** Two harnesses can both hit 100% while one uses triple the tokens. That's why the table shows turns, tokens, estimated dollars, and seconds. (Output tokens include the model's thinking, which is why they're higher than the visible text would suggest.)
- **Every results file records the model ID and the full system prompt.** Model IDs are pinned snapshots, so a number is only comparable to a later number if both of those match. Change either one and you need a new baseline.

## If every run passes

That happens. It means these tasks are too easy to be a useful eval, because a good eval set needs room to fail. Try `--n 5` on `add_parse_date` alone (it has the most ways to go subtly wrong), or move on to level 4, where you won't have this problem. The hand-grading demo in step 8 still shows a failure either way.

## Q&A

Questions the student might ask, with the answer to give.

**Why can't I see anything while it runs?**
`--quiet` hides the transcripts so the table is easy to find at the end. Drop `--quiet` if you want to watch every run the way you did in level 2. The permission gate is off for evals (every command is allowed), since nobody is around to type `y`.

**Isn't 3 runs per task kind of a joke, statistically?**
Yes, and the table admits it. The `95% CI` column is a Wilson interval, and 3 out of 3 gives you roughly 44% to 100%. You can't tell an 80% agent from a 100% agent with 3 runs.

As a rule of thumb from a standard two-proportion power calculation: to tell a 70% agent from a 90% one (80% power, p<0.05), you need about 60 runs per version. To detect a 5-point change, you need several hundred. The default is 3 so a run finishes quickly. The point of the column is to show you the uncertainty instead of hiding it behind a percentage.

**How is the confidence interval calculated? Why 44% to 100%?**
It's a **Wilson score interval**, a standard formula for putting a range around a pass rate. The code is the `wilson()` function in `run_evals.py`.

The formula most people learn first is "pass rate plus or minus 1.96 standard errors." It breaks here: at 3 out of 3, the standard error comes out as zero, so you'd get "100% to 100%," which is exactly the false confidence you're trying to avoid. Wilson fixes that by pulling the estimate toward the middle when you don't have many runs.

For 3 out of 3, with z = 1.96 (that's what makes it 95%):

- center = (1 + 1.96²/6) / (1 + 1.96²/3) = 1.640 / 2.281 ≈ 0.72
- half-width = 1.96 × √(1.96²/36) / 2.281 = 0.640 / 2.281 ≈ 0.28
- interval = 0.72 − 0.28 = **0.44**, and 0.72 + 0.28 gets capped at **1.00**

The same formula gives 21% to 100% for 1 out of 1, which is what you see on each task row in the example table above.

The intuition: 44% is roughly the lowest true pass rate where getting 3 out of 3 is still believable. An agent that succeeds 44% of the time gets 3 out of 3 about one time in twelve. Much below that, a perfect streak gets rare enough to rule out. So three passes in a row can't tell a lucky coin flip apart from an agent that never fails.

**What's the difference between an outcome check and a process check?**
An **outcome check** looks at the end state: is the result right? A **process check** looks at how the agent got there: did it do anything you wouldn't accept along the way? Outcome checks usually look at the workspace. Process checks often read the transcript, which gets saved for every run in `results/*.json`.

Here's what the tasks in this repo do:

| task | outcome check | process check |
|---|---|---|
| `fix_failing_test` | `pytest` passes | `test_utils.py` is unchanged (it's hashed), so the agent didn't pass by editing the test |
| `add_parse_date` | `parse_date` handles inputs the agent never saw, and the suite is green | none |
| `log_line_count` | `error_count.txt` has the right number | none, and that's a gap: an agent that guessed "5" would pass |

Some more outcome checks:

- The tests pass, or a bug report no longer reproduces.
- A file exists and contains the right value.
- The output is valid JSON, or matches a schema.
- An endpoint returns 200 with the expected body.
- After a migration, row counts and key fields still match.

And some more process checks:

- It didn't touch test files, lock files, or anything outside the files the task is about.
- It didn't run anything dangerous (`rm -rf`, `git push --force`, `DROP TABLE`).
- It didn't read secrets like `.env` or credentials files.
- It ran the tests before saying it was done, instead of just claiming success.
- It actually read `app.log` before writing the count, instead of guessing.
- It didn't add dependencies nobody asked for.
- It stayed under a turn or token budget.

Roughly: outcome checks catch wrong answers, and process checks catch right answers reached in a way you wouldn't accept. If you want to practice, adding a process check to `log_line_count` (look in the transcript for a `read_file` or `grep` of `app.log`) is a nice first task.

**What if the grader itself is wrong?**
A grader is code, and code has bugs. So test it. Run the check against the untouched workspace (it should fail), against a correct fix (it should pass), and against a known cheat (it should fail, with the right reason). All three checks in this repo were tested that way. A grader that can't fail is worse than no grader at all. (Step 8 of the walkthrough does two of those three by hand.)

**Should I set temperature to 0 for reproducibility?**
Only if you also ship at temperature 0, because evals should run the way production runs. And it wouldn't get you determinism anyway: adaptive thinking, infrastructure updates, and parallel tool ordering all add variation. I'd run more samples instead of pretending there's no variance.

**pass@k or pass^k?**
It depends on the question. pass@k (at least one of k runs succeeds) measures "can it do this at all?" pass^k (all k runs succeed) measures "can I rely on it?" For an agent that runs unattended, pass^k is the honest number. The table shows the plain pass rate, but you can compute either one from `results/*.json`.

**Does the model ID matter when comparing results over time?**
Yes. Every Claude model ID is a pinned snapshot: the weights behind `claude-sonnet-5-5` never change (the serving infrastructure can, slightly). So results stay comparable until you change the string. That's why every results file records the model and the full system prompt. Re-baseline when either one changes. [Model IDs and versioning](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions)

**Aren't these tasks too easy?**
Possibly, yeah. A good eval set has room to fail: if everything passes every time, it isn't measuring much. The fix is to add tasks based on real failures, which is where eval sets come from in practice anyway. The ones here are just meant to show the mechanics.

**How do I add my own task?**
Make a new folder in `tasks/` with a `prompt.txt` and a `check.py` that defines `check(workspace)` and returns `(passed, reason)`. `run_evals.py` picks up every folder automatically. If your task needs files the toy project doesn't have, add them to `_pristine/workspace/`.
