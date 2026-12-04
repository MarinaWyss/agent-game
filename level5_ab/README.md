# Level 5: Change one thing, measure everything

**Goal:** get into the loop you'd actually use day to day. Edit the harness, re-run the evals, read the difference.

_This is the teacher's script. The student follows the "Level 5" section of `RUNBOOK.md` and types only what's there._

## What we're doing

The student copies the system prompt, adds one line to the copy, and runs every eval from levels 3 and 4 against both versions. `run_all.py` prints the results side by side. The loop, tools, turn cap, and judge are identical between A and B. Only the words in the system prompt change.

```mermaid
flowchart LR
    A["SYSTEM.md<br/>(baseline)"] --> E["level 3 + level 4<br/>same tasks, same judge"]
    B["SYSTEM_v2.md<br/>(one line changed)"] --> E
    E --> T["side-by-side table<br/>pass rates, tokens, turns"]
```

## Why

Everything so far has been building up to the question people ask most often: I changed something, so is it better? Without evals, people try a prompt tweak on one example and go with their gut. Here the student changes one line and gets a table for both versions.

With only 2 runs per task, most of the differences will be noise. In one test run, B dropped one criterion on one task and used more tokens on another, and neither meant anything at that sample size. The goal here isn't to crown a winner. It's to get comfortable with the workflow, and to see first-hand how little a small sample can tell you.

Edit, re-run, read the difference: that's how you improve an agent without fooling yourself. And the exact same loop answers "is the new model better for my task?" Just change the model instead of the prompt and run it again.

## Concepts to explain

### A and B

**A is `SYSTEM.md`, the original. B is `SYSTEM_v2.md`, the one with the extra line.** Every row of the table ran both versions on the same task, the same number of times. This is an A/B test: hold everything fixed except one thing, so any difference in the numbers comes from that one thing (or from noise).

### How to read the table

Here's a real table, from a run with `--n 2`:

```
                         A pass   B pass    A tokens  B tokens   A turns B turns
----------------------------------------------------------------------------------
add_parse_date            2/2      2/2        11,955    10,970       5.0     4.5
fix_failing_test          2/2      2/2         7,727     8,707       4.5     5.0
log_line_count            2/2      2/2         8,663     8,714       6.0     6.0
----------------------------------------------------------------------------------
commit_message (judge)    6/6      6/6         6,637     9,284       4.0     5.0
explain_trace (judge)     7/8      8/8         1,988     1,982       2.0     2.0
write_readme (judge)      6/6      5/6        13,024    14,196       5.0     5.5

saved to level5_ab/last_run.json
```

The table has two halves, and the pass columns mean different things in each:

- **The top three rows are the level 3 tasks.** `2/2` means both runs passed the code check. It's out of 2 because of `--n 2`.
- **The bottom three rows, marked `(judge)`, are the level 4 tasks.** Here the pass column counts _criteria_, not runs: the number of criteria the judge passed, out of criteria times runs. In this sample, `commit_message` has 3 criteria and ran twice, so it's out of 6. `explain_trace` has 4 criteria (one is the word count, checked by code), so it's out of 8. The judge grades each output once here, not twice.

The student's denominators in the bottom half will be bigger than this sample's. They added a criterion to each rubric in level 4, and this sample was run before any were added. With their extra criterion, `commit_message` is out of 8, for example.

The other columns are averages per run, for the agent doing the task:

- **Tokens** is everything the agent sent and received in one run, on average, including input read from the cache and the model's thinking. For the `(judge)` rows, it's the agent's tokens for writing the text, not the judge's tokens for grading it.
- **Turns** is how many trips around the loop the agent took, on average. A `.5` just means the two runs took different numbers of turns (say, 4 and 5).

### What the sample table says

Honestly: no real difference. This is the order to read any A/B table in:

1. **Start with the pass columns.** All three level 3 tasks are tied at `2/2`. On the level 4 side, B gained one criterion on `explain_trace` (`8/8` vs `7/8`) and lost one on `write_readme` (`5/6` vs `6/6`). That's one point up and one point down, which nets to zero. And with only 2 runs, a single criterion flipping is well within the noise. The judge itself can flip a borderline criterion between two gradings of the _same_ text (level 4 showed that).
2. **Then look at cost.** Most token counts are within about 10% of each other, which is also noise at this sample size. The one that stands out is `commit_message`: about 40% more tokens for B (9,284 vs 6,637) and one more turn on average. That's worth a look, because it's a cost difference even if quality didn't change. Depending on the line that was added, that might make sense (an instruction like "run the tests before and after" literally adds steps). With 2 runs, though, it could also be one run that took a detour.
3. **Then decide.** The honest conclusion from this table is "B isn't clearly better or worse, and it might cost a bit more on one task." If the difference mattered, the next step would be more runs (`--n 5` or more), not a decision.

That's not a disappointing result. It's the most common one, and it's exactly what a gut check on one example would have missed.

## The demos

| demo | who runs it | what it shows |
|---|---|---|
| The A/B run: `run_all.py --n 2` | the student, from the runbook | one changed line, measured on every task from levels 3 and 4 |
| Digging into a difference: level 4 on its own with the new prompt | you, if a `(judge)` row differs and there's time (it isn't in the runbook) | the table says where A and B differ, and the per-criterion view says why |
| Back to the level 0 diagram | the student, from the runbook | everything in the repo fits in that one picture |

## Walkthrough

### Step 1: Make the variant

**Runbook:**

```
cp harness/SYSTEM.md harness/SYSTEM_v2.md
```

Then they open `harness/SYSTEM_v2.md` and add one line at the end. The runbook lists four candidates:

- `Always run the existing tests before changing any code, and again after.`
- `Never modify test files. If a test looks wrong, say so instead of changing it.`
- `Before writing any file, explain your plan in one sentence.`
- `Be concise. Keep any prose you write under 100 words.` (watch what this one does to the README task)

**Say:** pick the one line you think would make the agent better, or write your own. Only one, so we know what caused any change.

**Ask before running:** "Which tasks do you expect your line to help? Which might it hurt?" Write the prediction down. It makes the table much more interesting to read.

### Step 2: Run both versions

**Runbook:**

```
python level5_ab/run_all.py --n 2
```

**Say:** that's 2 runs x 6 tasks x 2 versions = 24 agent runs, plus 12 judge calls. It's the longest run in the repo, with nothing to do until it finishes. If time is short, `--skip-level4` cuts it in half.

**They should see:** mostly progress headers like `######## variant B: level 4 ########`. It runs everything for A first (level 3, then level 4), then everything for B. The table only shows up at the very end.

**While it runs:** go through "How to read the table" and "What the sample table says" above, using the sample. By the time their own table prints, they'll know how to read it.

### Step 3: Read their table

**They should see:** a table shaped like the sample, with their own numbers.

**Walk it in the same order:** pass columns first, then tokens and turns, then what they'd conclude. Compare it against the prediction from step 1.

**Say:** with 2 runs, 2 out of 2 versus 1 out of 2 is not a result. If you cared about the difference, you'd run more, not decide.

### Step 4: Teacher demo, digging into a difference (optional)

The table tells you _where_ A and B differ, not _why_. To find out why:

- **For the level 3 rows,** each variant's full results, with every transcript, are saved in `level3_evals/results/` as `*-ab-A.json` and `*-ab-B.json`. Open the B file and read what the agent did differently.
- **For the `(judge)` rows,** `last_run.json` only keeps the totals. To see which criterion changed and the judge's reason, run level 4 by itself with the new prompt and a separate label:

```
python level4_judge/judge.py generate --n 2 --quiet --system harness/SYSTEM_v2.md --label v2
python level4_judge/judge.py grade --twice --label v2
```

That gives the same per-criterion breakdown as level 4, for version B, without touching the original results.

### Step 5: Say what this repo didn't cover (nothing to type)

Be clear with the student about what they just did: they built one small agent, with three tools, on a toy project, and measured it with six tasks. That's enough to see how all the pieces fit together. It's nowhere near the whole field. Here's some of what was skipped, roughly in the order they'd probably run into it:

- **Prompt engineering.** Our system prompt is six lines, and we changed one of them. Real agents have long, carefully tested prompts: how to plan, when to ask for help, what to do when stuck, examples of good and bad behavior. Tool descriptions are prompts too, and they're often where the biggest wins are.
- **Better tools.** Three generic tools is the bare minimum. Claude Code has a dozen purpose-built ones (`Edit`, `Grep`, `Glob`, and so on), and designing tools the model uses reliably is a big part of building a good agent.
- **More complex agents.** Ours is one loop that runs until it's done. Real systems add planning steps, subagents that handle part of a task with their own context, multiple agents working together, memory that lasts across sessions, and context management for tasks too long to fit in one conversation.
- **Retrieval (RAG).** Our agent can see every file because there are only five. On a real codebase or a pile of documentation, the agent has to _find_ the right information first, through search or embeddings or both. Retrieval is its own system with its own failure modes, and you'd evaluate it separately: did it find the right thing, before you even ask whether the answer was right.
- **Security.** We mostly ignored it, and level 2 admitted that the sandbox is basically decorative. Real agents need real isolation (containers, limited permissions, no access to secrets they don't need), protection against prompt injection from files and web pages the agent reads, and limits on what any single action can do. An agent with a shell is a security problem first and a productivity tool second.
- **Much bigger evals.** Six tasks with 2 or 3 runs each is a demo. Real eval sets have hundreds of tasks, many of them collected from real failures, with enough runs to say something statistically. They also evaluate the whole path an agent took (did it take a sensible route, not just did it end up right), run in CI on every change, and track cost and speed alongside quality.
- **Evals in production.** Everything here runs offline, on tasks you wrote. Once real people use an agent, you also need monitoring, logging and tracing, a way to collect failures and turn them into new eval tasks, and human review of a sample of real outputs. The level 4 calibration habit never really ends.
- **Cost and speed.** We looked at token counts, but didn't optimize them. In practice there's a lot to do: caching, batching, using a smaller model for easy steps, and deciding how much thinking each step actually needs.

None of this changes the core idea, though. Every one of those is either something inside the loop, something in the box around it, or a way of measuring whether the box is any good. That's still the map.

### Step 6: Close the loop

**Runbook (Open):** `level0_watch/README.md`, the first diagram.

**Say:** everything in this repo fits in that one diagram, plus a box around it. Claude Code is that box with a lot of good engineering inside, and evals are how you find out whether your box is any good.

## Takeaways

- **This is why you wrote the evals.** Without them, "I added a line and it seemed better" is the whole story. With them, you can say B passed 11 of 12 where A passed 9, used 20% more tokens, and got worse on the README task. You can't really argue with the table; you can only argue about what to measure.
- **Prompt changes have side effects.** The "be concise" line probably helps the commit message and hurts the README. Every change to a shared system prompt is a change to every task it touches. A mixed eval set catches that. A single happy-path test doesn't.
- **At this sample size, noise is real.** 2 out of 2 versus 1 out of 2 is not a result. The fix is cheap, though: run `--n 5` overnight. Evals are something you can afford to run a hundred times, which you definitely can't say about a human reviewer.
- **This is also how you'd compare models.** Set `AGENT_MODEL` in `.env` and re-run. Same table, different question. Everyone wants to know "is the new model better for my task?", and this is the only honest way I know to find out.

## Q&A

Questions the student might ask, with the answer to give.

**I added "never modify test files" to the prompt and the test-editing failure went away. Didn't I just overfit to the eval?**
Kind of, and that's fine when the eval captures behavior you actually want. The real danger is the bigger version of this: tuning the prompt until the six tasks in this repo pass and then deciding the agent is good. Those six tasks are your eval set, not the world. Keep some tasks held back, add new ones from real failures, and treat a change that helps one task and hurts another as useful information, not noise.

**B scored 5/6 and A scored 4/6. Is B better?**
Not on that evidence. With 2 runs per task you've learned almost nothing about the pass rates, but quite a lot about how things fail (so read the reasons). The honest conclusion is "B looks promising, let's run 20 more," not "B is better."

**Why are the level 4 rows counted in criteria instead of runs?**
Because each text output gets graded on several criteria. The number on the right is criteria times runs: a task with three criteria and `--n 2` is out of 6, and one failed criterion in one run shows up as `5/6`. It's a finer-grained number than pass/fail per run.

**How would this run in CI?**
Same scripts, either on a schedule or on every change to `SYSTEM.md`. Store the results in the repo so the diffs are easy to review, and fail the build on a regression bigger than the noise you've measured. For runs that don't need to be fast, the Message Batches API is 50% off. You can also run things in parallel with a thread pool, as long as you stay within your rate limits.

**Can I compare models the same way?**
Yes. Set `AGENT_MODEL` in `.env`, re-run, and compare the tables. That's the honest answer to "is the new model better for my task?", and honestly it's the main reason to have an eval set at all.
