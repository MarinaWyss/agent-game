# Level 4: Evals, the hard kind

**Goal:** grade outputs that have no single right answer, without pretending they do.

_Read the intro and the walkthrough straight through. The commands are in the "Level 4" section of `RUNBOOK.md`. The reference section and the Q&A at the bottom are there for when a question comes up._

## Intro

In level 3 every task had a right answer that code could check. Most of what agents write has no such answer. Nobody can write an `assert` for a good commit message or a clear explanation.

Teams usually do one of two things with that kind of output. They skip grading it, or they ask a model "is this good?" and trust whatever it says.

This level takes the path in between. We write down what good means as pass/fail criteria. A second model applies them. Then we check that model against our own judgment before we trust it.

That second model is called an **LLM judge**. It's one API call, with no loop and no tools. It gets the task, the rubric, and the agent's output, and it returns pass or fail for each criterion, with a reason.

```mermaid
flowchart LR
    G["generate<br/>agent writes 3 texts"] --> O[(outputs.json)]
    R["rubric.md<br/>criteria you wrote"] --> J
    O --> J["grade<br/>judge model: pass/fail<br/>per criterion + reason"]
    O --> H["calibrate<br/>you grade by hand"]
    J --> C["compare<br/>you vs the judge"]
    H --> C
```

## Walkthrough

### Step 1: Meet the three tasks and fill in the rubrics

There are three tasks, all on the same toy project:

- `commit_message`: fix the bug, then reply with only a commit message.
- `explain_trace`: explain a stack trace to a junior engineer, in under 150 words.
- `write_readme`: write a README for the project.

Each task folder has a `rubric.md`: a list of pass/fail criteria, plus one `TODO` line.

**Change:** in each of these files, replace the line that starts with `- TODO:` with a criterion of your own. Keep the `- ` at the start of the line.

- `level4_judge/tasks/commit_message/rubric.md`
- `level4_judge/tasks/explain_trace/rubric.md`
- `level4_judge/tasks/write_readme/rubric.md`

Decide what _you_ would want from a good commit message, explanation, or README, and write it in. It takes a couple of minutes, and it's the most important part of the level.

**Notice:** the `max_words: 150` line in the `explain_trace` rubric. Code checks that one, because models are bad at counting.

### Step 2: Generate the outputs and grade them twice

**Run:**

```
python level4_judge/judge.py generate --n 2 --quiet
python level4_judge/judge.py grade --twice
```

`generate` runs the agent six times (3 tasks x 2) and saves what it wrote. `grade --twice` has the judge grade every output twice.

**You should see:** each criterion marked `[PASS]`, `[FAIL]`, or `[SPLIT]`, with the judge's one-sentence reason from both rounds. Then a table of criteria passed.

**Notice:**

- `[SPLIT]` means the judge disagreed with itself about the same text.
- Look at _which_ criterion splits. It's usually the vaguest one, such as "pitched at a junior engineer." The clear-cut ones stay put. A split says more about the criterion than about the judge.
- `[checked by code]` lines never went to the judge.

### Step 3: Ask for a score instead

**Run:**

```
python level4_judge/judge.py grade --numeric --twice
```

Same outputs, but now the judge gives one 1-to-10 score for each.

**You should see:** two scores per output, marked `<-- drifted` when they differ.

**Notice:** the same text can get a 4 and then a 6, and the number doesn't say why. Pass/fail per criterion stays put; a vibes-based score doesn't.

### Step 4: Ask which one is better

**Run:**

```
python level4_judge/judge.py pairwise
```

The judge sees both outputs for a task and picks the better one. Then the order is swapped and it's asked again.

**You should see:** `consistent` or `FLIPPED` for each task.

**Notice:** `FLIPPED` means the judge preferred whichever output it saw first (or second) both times. That's position bias. No flips at all is a normal result too, because the bias mostly shows up when two outputs are close.

### Step 5: Read the judge's instructions

**Open:** `level4_judge/JUDGE_PROMPT.md`

**Notice:** "be strict and literal" and "do not reward effort, length, or confidence." Without those lines, the judge grades like a really nice teacher. The three placeholders are nearly everything the judge gets to see: the task, the rubric, and the output.

### Step 6: Grade by hand

So far the judge has only been checked against itself. Now we check it against a person. This is the part engineers tend to skip, and it's the part that matters most.

**Run:**

```
python level4_judge/calibrate.py grade --demo
```

It asks 5 pass/fail questions, each about one criterion on one output. Type `p` or `f`.

Two rules while grading:

- Grade what the criterion says, not what you'd have meant by it. If you can't decide, notice that. It's a finding, not a mistake on your part.
- Don't look back at the judge's grades first. Once you've seen its answer, it's hard not to anchor on it.

### Step 7: Compare with the judge

**Run:**

```
python level4_judge/calibrate.py compare
```

**You should see:** your verdict next to the judge's for each question, an agreement percentage, and the judge's reason for every row where the two of you disagree.

**Notice:** the rows marked `<--`. Those are the ones that matter. Read the judge's reason for each.

### Step 8: Decide what each disagreement means

Nothing to type here. For every `<--` row, ask: is the judge's reason a fair reading of the words in the rubric?

| what the judge's reason shows | what it means | what to do |
|---|---|---|
| a fair reading, just not the one you meant | the criterion is ambiguous | rewrite it until there's only one reasonable reading |
| it misread the output, or missed something that's there | the judge is the problem | make the criterion more explicit, add an example, tighten `JUDGE_PROMPT.md`, or try a stronger judge model |
| it couldn't have known (it says it can't verify something) | the judge is missing information | give it what it needs, the way `write_readme` now gets the project files, or move the check to code |
| you disagree with a `[checked by code]` result | the code measures something different than you expected | fix the check, or rename it so it says what it really measures |

Most of the time it's the first row, and the fix is rewriting the criterion until it can only be read one way.

### Step 9: What comes after

Nothing to type here either. After changing a criterion, you'd grade again, by judge and by hand, until you agree on every criterion you plan to let the judge handle alone. On a real team you'd grade far more than five outputs, and more than one person would do the grading.

## Takeaways

- Writing the rubric _is_ the eval. Deciding what good means stays a human job.
- Pass/fail per criterion beats a score out of 10.
- If you can count it, let code count it.
- The judge is a model, so it has model problems. Check it before trusting it.
- Calibration is how you earn the right to automate.

Next, level 5: with code checks and a checked judge in hand, we can finally ask whether a change made the agent better.

## Reference

### What's an LLM judge?

An **LLM judge** is just another call to a model, with a different job. Instead of asking it to do the task, you show it someone else's attempt and ask it to grade it.

It's not an agent. There's no loop and no tools here. `judge.py` sends one request and gets one answer back. The request is built from `JUDGE_PROMPT.md`, with three things filled in:

1. **The task** the agent was given (from `prompt.txt`).
2. **The rubric** (the criteria from `rubric.md`).
3. **The agent's output** (its final reply, or the file it wrote).

For `write_readme` there's a fourth thing: **the project itself**, meaning the list of files plus the contents of `utils.py` and `test_utils.py`. Without it, the judge has no way to check whether the README made anything up. (There's more on why in the Q&A.)

The prompt tells the judge to grade each criterion as pass or fail, to be "strict and literal," and to reply with JSON only, shaped like this:

```
{"grades": [{"criterion": "Body explains WHY the change was needed ...", "pass": true, "reason": "The body says the test expects lowercase slugs."}, ...]}
```

`judge.py` reads that JSON and prints one line per criterion: PASS or FAIL, plus the judge's one-sentence reason. Criteria that are really measurements, like `max_words: 150`, never go to the judge at all. Code checks those.

The judge is a different, cheaper model from the agent: `JUDGE_MODEL` in `harness/__init__.py`, which defaults to Haiku. There's a reason it's not the same model, and it's in the Q&A.

**Why use one?** Because nobody wants to read every output by hand every time they change something. A judge can grade hundreds of outputs in minutes, it doesn't get tired or bored, and it applies the same written criteria every time.

**Why not trust it blindly?** Because it's a model, so it has model problems. It can be inconsistent, it can be swayed by length or confident wording, and it can misread a criterion you thought was clear. That's what the rest of this level is about: making the judge's job as narrow as possible, measuring how much it wobbles, and checking it against humans before relying on it.

### The three tasks

Before you can say what a good answer looks like, you need to know the question. Each task is a folder in `tasks/` with a `prompt.txt` (exactly what the agent is told), a `task.json` (which part of the run gets graded), and a `rubric.md` (what counts as good). All three run on the same toy project as before.

- **`commit_message`.** The agent is told: _"The test suite has one failing test. Fix it, then reply with ONLY a git commit message for the change (subject line, blank line, body). Nothing else in your final reply."_ So it fixes the same `slugify` bug from the earlier levels, and what gets graded is its final reply: the commit message itself. The rubric already checks for a short, imperative subject line ("Fix ...", not "Fixed ..."), a body that explains _why_ the change was needed and not just what changed, and no extra chatter around the message.
- **`explain_trace`.** The workspace has a `trace.txt` with a short Python stack trace: a checkout request crashed with `KeyError: 'shipping_address'` because the `user` dictionary had no shipping address when `build_order` ran, on line 58 of `orders.py`. (Those files don't exist in the workspace. The agent only gets the trace, like you would from an error alert.) The agent is told to explain to a junior engineer who's been on the team for two weeks what went wrong and what to look at first, in under 150 words, without changing any files. Its final reply gets graded. The rubric already checks that it names the real cause, points to a concrete first place to look, pitches it at a junior engineer, and stays under 150 words.
- **`write_readme`.** The agent is told: _"Write a README.md for this project. Someone who has never seen the code should understand what it does and how to run the tests."_ This time what gets graded is the `README.md` file it writes, not its reply. The rubric already checks that the first few lines say what the module is for, that it gives the exact command to run the tests, and that it doesn't make up features or files. One thing to know: the `slugify` bug is still there during this task (nobody asked the agent to fix it), so the README it writes will often mention a failing test or a "known issue."

### Reading the output

**`grade --twice`** prints every criterion with both rounds of grading underneath:

```
  [PASS] Correctly identifies the cause: the user dict has no "shipping_address" key ...
         pass: The output states that line 58 does `user["shipping_address"]` ...
         pass: The output states that build_order runs user["shipping_address"] ...
  [SPLIT] Pitched at a junior engineer: no unexplained jargon, ...   <-- judge disagreed with itself
         pass: The language is plain and not condescending, though terms like "call chain," "500," ...
         fail: The output uses unexplained jargon such as 'a 500' (HTTP status), 'call chain', ...
  [FAIL] max words 150  [checked by code]
         fail: 152 words (checked by code)
```

- **`[PASS]` / `[FAIL]`** means both rounds agreed. **`[SPLIT]`** means they didn't.
- **Look at _which_ criterion splits.** In this run it was "pitched at a junior engineer," in both explanations, and never any of the clear-cut ones. The two rounds noticed the same words ("call chain," "a 500," `.get()`) and just disagreed about whether they count as jargon. That's not really the judge being flaky. It's the criterion being vague. If you replaced it with something like "explains any term a junior engineer might not know, such as HTTP status codes," it would likely stop splitting.
- **`[checked by code]`** lines never went to the judge. That's why both rounds always match.

At the end there's a table:

```
task                criteria passed
------------------------------------
explain_trace r1         4/4
explain_trace r2         2/4
...
overall                 18/20      (90%)
```

The table only counts the **first round**. So a `[SPLIT]` criterion counts as a pass or a fail depending on what round 1 happened to say. In this run, both explanations split on the junior-engineer criterion, but round 1 passed it for the first one and failed it for the second. That's part of why one scored `4/4` and the other `2/4` (the second one also went over the word limit). The second round exists to show you the wobble, not to change the score.

**`grade --numeric --twice`** prints one score per round:

```
  scores: [4, 6]   <-- drifted
    ... runs about 157 words, over the 150-word limit.
```

Two things to notice here. First, the same text got a 4 and a 6, and nothing in the score tells you why. Second, the judge guessed the word count, and got it wrong: code counted 152. In numeric mode, the judge still sees the "under 150 words" in the task, so it tries to count, and that's exactly why the regular `grade` hands counting to code.

You may also see a text that passes every criterion in `grade` but only scores a 5 or 6 here. The score is picking up on something no criterion covers (in one run, a README whose example contradicted its own "known issue" note). That's a hint you might be missing a criterion. It's not a reason to switch to scores, since a score can't tell you _what_ it didn't like.

**`pairwise`** prints both orders for each task:

```
explain_trace
  order (1,2): prefers run 1  Output A names the cause ... whereas Output B runs about 150 words ...
  order (2,1): prefers run 1  ... Output A likely exceeds the 150-word limit, while Output B stays under it.
  consistent
```

The `prefers run N` part is already translated back to run numbers. The reasons aren't, though. In the `(2,1)` line, "Output A" is run 2, because that's the one the judge saw first. So the two reasons above actually agree with each other. If you see `FLIPPED`, the judge preferred whichever output came first (or second) both times, which is position bias. Getting `0 of 3 comparisons flipped` is a normal result too.

### Calibration in detail

**Instructions that seem easy to check are often confusing.** This is the part engineers tend to skip, and it's the part that matters most.

"Pitched at a junior engineer: no unexplained jargon" probably looks clear. But the judge may have just split on that exact criterion: same output, same words, two different verdicts. And it wasn't being random. Both rounds pointed at the same terms ("call chain," "a 500," `.get()`) and disagreed about whether they count as jargon. If the judge can read a sentence two ways, so can a person.

Calibration is how you find that out on purpose, instead of discovering it later when your eval numbers stop making sense. You grade the same outputs the judge graded, using only the rubric's words. Then you line up your answers next to the judge's and look at every place they differ. Each difference points at a sentence that can be read more than one way, or at a judge that's misreading it.

#### Grade some outputs yourself

```
python level4_judge/calibrate.py grade --demo
```

`--demo` asks you **5 questions** instead of all 20. It picks the interesting ones: anything the judge disagreed with itself on, then criteria where the judge gave different verdicts on the two runs of the same task, then anything it failed, and then one criterion from each task to round it out. (It skips the `[checked by code]` criteria, since there's nothing to calibrate about counting words.)

It starts with a short explanation, then shows you each output followed by the questions about it, like this:

```
======================================================================
commit_message (run 1)
======================================================================

WHAT THE AGENT WAS ASKED:
  The test suite has one failing test. Fix it, then reply with ONLY a git commit message ...

WHAT IT PRODUCED (its final reply):
  | Lowercase slugs in slugify
  |
  | slugify() documents that it turns "Hello World!" into "hello-world".
  | It never lowercased its input, so it returned "Hello-World". ...

  QUESTION 1 OF 5. Does the output above pass this criterion?
    Subject line is 72 characters or fewer and written in the imperative ("Fix ...", not "Fixed ..." or "Fixes ...")
    pass or fail? [p/f]
```

So you're never grading the output as a whole. Each question is one yes/no call: does _this_ output meet _this_ criterion? Type `p` or `f`, and it moves on. It doesn't call the API, and your answers are saved to `results/human-me.json`.

A few things that make this work better:

- **Grade what the criterion says, not what you meant when you wrote it.** If you can't decide, notice that. It's a finding, not a mistake on your part.
- **Don't look back at the judge's grades first.** Once you've seen its answer, it's really hard not to anchor on it.

**In real life, you'd do a lot more than 5.** Drop `--demo` and it asks every criterion on every output (20 questions here), and a real eval set would have far more outputs than six. You'd also want more than one human grading, independently. More on that under "Do it again" below.

#### Compare yourself with the judge

```
python level4_judge/calibrate.py compare
```

You get one row for each question you answered, with your verdict next to the judge's. Then, for every row where you disagree, it shows the judge's reason. Here's a real run where the human grader was strict about jargon:

```
task / criterion                                                   me    judge
--------------------------------------------------------------------------------
commit_message r1: Subject line is 72 characters or fewer an     pass     pass
explain_trace r1: Correctly identifies the cause: the user d     pass     pass
explain_trace r1: Pitched at a junior engineer: no unexplain     fail     fail
explain_trace r2: Pitched at a junior engineer: no unexplain     fail     pass  <--
write_readme r1: States in the first few lines what the modu     pass     pass

agreement (share of criteria where both graders gave the same verdict):
  me vs judge: 4/5 (80%)

where the graders disagreed:

  explain_trace run 2, criterion 3: Pitched at a junior engineer: no unexplained jargon, ...
    me: fail, judge: pass
    judge's reason: The explanation is plain and assumes Python basics like KeyError and dictionaries,
    though terms like 'call chain' and '.get()' are used without explanation, which is borderline.
```

- **`<--`** marks every row where you and the judge disagree. Those are the rows that matter.
- **The agreement line** is a quick summary, but look at _where_ the disagreement is. Here it's the same vague criterion that split earlier, which is not a coincidence.
- **The judge's reason** is the most useful part. In this example, the judge noticed exactly the same words you did ("call chain," `.get()`) and just drew the line in a different place. It even called its own verdict "borderline."
- **The `judge` column** uses the first round from your last `judge.py grade` run, the same as the pass-rate table.

If you change the outputs (by running `generate` again) or edit a rubric, your old grades no longer line up with what's in front of you. `compare` checks for that, skips grades that are out of date, and tells you to re-grade.

#### Decide what each disagreement means

For every `<--` row, read the judge's reason and ask: is this a fair reading of the words I wrote?

| what the judge's reason shows | what it means | what to do |
|---|---|---|
| a fair reading, just not the one you meant | the criterion is ambiguous | rewrite it until there's only one reasonable reading |
| it misread the output, or missed something that's there | the judge is the problem | make the criterion more explicit, add an example, tighten `JUDGE_PROMPT.md`, or try a stronger judge model |
| it couldn't have known (it says it can't verify something) | the judge is missing information | give it what it needs, the way `write_readme` now gets the project files, or move the check to code |
| you disagree with a `[checked by code]` result | the code measures something different than you expected | fix the check, or rename it so it says what it really measures |

In the example above, it's the first row: "borderline" is the judge telling you the criterion has a gray zone. Most of the time the fix is rewriting the criterion. A few moves that tend to help:

- **Name the specifics.** Instead of "no unexplained jargon," try "explains any term a two-week junior might not know (for example HTTP status codes or `.get()`), or avoids using it."
- **Split it.** "No unexplained jargon, no condescension, assumes they know Python basics" is really three criteria. If you and the judge disagree on it, you can't tell which part you disagree about.
- **Make it observable.** "Is clear" is a feeling. "Names the file and line number to look at first" is something two readers can check the same way.
- **Add an example of a pass and a fail** right in the rubric line, if the boundary is subtle.

#### Do it again

After you change a criterion, re-run `judge.py grade --twice`, then grade by hand again (your old grades get skipped automatically, since the rubric changed). You're done when you and the judge agree on every criterion you plan to let it handle alone.

And it's not a one-time thing. New outputs bring edge cases nobody thought of when the rubric was written. Every time you change the rubric, the agent, or the judge model, it's worth re-checking a sample by hand. A judge you calibrated once, months ago, against outputs that don't look like today's, isn't really calibrated anymore.

**On a real team, grade more and add more readers.** Five questions and one person is enough to learn the habit, not enough to trust a judge. In practice you'd grade a much bigger sample (every criterion, on enough outputs to cover the edge cases), and you'd have several people grade the same items independently.

The reason for multiple people is that it lets you measure **inter-annotator agreement**: how often your human graders agree with _each other_. That number matters more than it sounds. If two careful people only agree 70% of the time on a criterion, the criterion is ambiguous, and there's no stable "right answer" to check the judge against. The simplest measure is percent agreement, which is what `compare` prints. The standard one is **Cohen's kappa** (or Fleiss' kappa for more than two graders), which also corrects for agreement that would happen by chance. That correction matters when almost everything passes: two graders who both answer "pass" to everything agree 100% of the time without telling you anything.

The most useful extra grader is someone who _didn't_ write the rubric, because all they have is the words, and you also have everything you meant and didn't write down. `calibrate.py grade --name <their name>` saves their answers separately on the same machine, and `compare` shows every grader side by side, with agreement for each pair. A different judge model works as a cheap extra reader too: `JUDGE_MODEL=claude-sonnet-5-5 python level4_judge/judge.py grade` re-grades with Sonnet, and the `judge` column will show how it read your rubric. (Re-run plain `judge.py grade` afterwards to get the default judge back.)

### The demos

Every demo in this level is in the runbook.

| demo | what it is | what it shows |
|---|---|---|
| Fill in the rubrics | you write one criterion of your own in each `rubric.md` | deciding what "good" means is the human's job |
| `judge.py generate --n 2 --quiet` | the agent does each task twice and the six outputs are saved | the texts that everything after this grades |
| `judge.py grade --twice` | the judge grades every output twice, pass/fail per criterion | tight criteria stay stable, and a vague one splits |
| `judge.py grade --numeric --twice` | same outputs, one 1-to-10 score per round | scores drift between rounds and can't say why |
| `judge.py pairwise` | "which is better, A or B?", asked in both orders | position bias, when it shows up |
| `calibrate.py grade --demo` | you answer 5 pass/fail questions by hand | grading with only the rubric's words |
| `calibrate.py compare` | your verdicts next to the judge's | each disagreement points at a criterion to fix |

### The takeaways in more detail

- **Writing the rubric _is_ the eval.** "Subjective" tasks are mostly objective criteria nobody has written down yet. Once you write "subject line under 72 characters, imperative mood, body says why," there's very little subjectivity left. The model only applies the rubric. Deciding what good means is a human job, and it stays one.
- **Pass/fail per criterion beats a score.** A 7/10 doesn't mean much, and it moves between runs. "Fails criterion 2: the body doesn't explain why" is something you can act on, and you'll get the same answer next time. The `--numeric` demo shows this.
- **If you can count it, let code count it.** The `explain_trace` rubric has `max_words: 150`, which `judge.py` checks in Python and labels `[checked by code]`. Models are bad at counting. A word limit, a line count, "contains a code block," "is valid JSON": all of that belongs in code. Most real rubrics are a mix of code checks and judgment calls, and the judge only sees the judgment calls. (To watch the judge guess, change that line to "Under 150 words" and run `grade --twice`.)
- **The judge is a model, so it has model problems.** Position bias, verbosity bias (longer looks better), and self-preference (a model likes its own style). What helps: pass/fail against a rubric instead of head-to-head comparisons, checking both orders if you do compare, and using a different model as the judge than the one being graded. (`JUDGE_MODEL` and `AGENT_MODEL` in `harness/__init__.py` are different for exactly this reason.)
- **Calibration is how you earn the right to automate.** Without it, you're trusting that everyone reads your rubric the way you meant it, and the judge has already shown that they don't.
- **`JUDGE_PROMPT.md` is worth reading.** "Be strict and literal" and "do not reward effort or length" are doing real work in there.

### If the judge agrees with itself every time

Good! Pass/fail against a tight rubric _should_ be stable. The `--numeric` and `pairwise` demos are there to show what instability looks like. If pairwise doesn't flip either, the two outputs were probably pretty different in quality, which is fine. Position bias shows up when they're close.

## Q&A

**You're using a model to grade a model. Why would I trust that?**
You shouldn't, until you've checked it. That's what `calibrate.py` is for. You grade the same outputs against the same rubric, then compare against the judge. Where you disagree, the judge's reason tells you whether the criterion is ambiguous or the judge misread it, and you fix whichever one it is. Where you agree, you can let the judge handle that criterion on its own. Trust gets earned one criterion at a time.

**Why pass/fail per criterion instead of a score out of 10?**
A 7/10 is unstable (run `grade --numeric --twice` and watch it move), hard to interpret (7 out of what, exactly?), and doesn't tell you what to do. "Fails criterion 2: the body doesn't say why" is stable, clear, and tells you what to fix. Break the vague judgment into specific yes/no questions and there's very little subjectivity left.

**Why is the word count checked by code?**
Because language models can't count reliably. Any criterion that's really a measurement (length, line count, whether a specific string appears, valid JSON) belongs in code. The `max_words:` syntax in the rubric sends those to code and only sends the judgment calls to the model.

**Why is the judge a different model from the agent?**
Models tend to prefer their own style (self-preference bias), and using a different model reduces that. The tradeoff is that the judge has to be capable enough to apply the rubric. Haiku is fine for tight pass/fail criteria on short outputs. For subtler judgments, I'd use a stronger judge and accept the extra cost. Both models are set in `harness/__init__.py`.

**What's position bias, exactly?**
Ask a judge "which is better, A or B?" and it can lean toward one position no matter what's in it. `pairwise` asks in both orders, and if the preference flips, that's the bias. The fixes: grade each output against the rubric on its own (which is what `grade` does), or if you really need to compare, ask in both orders and only count verdicts that agree.

**Any other judge biases I should know about?**
Verbosity (longer looks better), confidence (sounding sure looks correct), and leniency (the really-nice-teacher problem). None of these go away completely. You measure them and correct for them.

**Why does the judge get to see the project files for `write_readme`?**
Because a judge only knows what's in its prompt. One of the `write_readme` criteria is "does not invent features, options, or files that don't exist in the project." Originally, the judge only got the README, so it had no idea which files existed. In test runs, it passed that criterion every single time while saying things like "I cannot verify the referenced files." Once it even pointed out that the README contradicted itself, and passed it anyway.

A check that can't fail is worse than no check, so now `task.json` for `write_readme` has a `context_files` list. `judge.py` adds those files, plus a list of everything in the project, to the judge's prompt. With that, a README that mentions a made-up `config.yaml` or a `--strict` flag fails with a reason naming both.

The general lesson: before you hand a criterion to a judge, ask what it would need to see to grade it. If the answer isn't in the prompt, either add it or move that criterion to a code check.

**What do `judge error`, `n/a`, or "no verdict" mean in the output?**
The judge didn't return a usable answer for that one (usually malformed JSON). The script tries to recover what it can, and if it can't, it says so and leaves that comparison out of the totals instead of guessing.

**Who writes the rubric?**
You do. This is the part that can't be automated, and it's also the part that's easiest to skip. Deciding that "a good commit message explains why" is a product decision, and the model only applies it. Keep the rubric versioned with the results (each grade in `results/` records the criterion text it was graded against), because changing a criterion changes what the number means.
