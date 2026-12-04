# Level 1: Build the loop

**Goal:** a working coding agent in ~70 lines.

_Read the intro and the walkthrough straight through. The commands are in the "Level 1" section of `RUNBOOK.md`. The reference section and the Q&A at the bottom are there for when a question comes up._

## Intro

In level 0 we watched the loop from the outside. We saw requests and results go by, but Claude Code's own code stayed hidden.

So now we build the loop ourselves, in one file, where nothing is hidden. The surprise is how little there is: one API call inside a `while` loop, a check for whether the model asked for a tool, a function that runs the tool, and a list of messages that grows every turn.

The file already has three tools and a function that runs them. The loop is a TODO. We'll hand that TODO to Claude Code, then run our own agent on the same bug as level 0.

```mermaid
flowchart TB
    subgraph file["agent.py"]
        T["TOOLS<br/>(schemas the model sees)"]
        R["run_tool()<br/>(what actually executes)"]
        L["run_agent()<br/>the loop, currently a TODO"]
    end
    L -->|messages.create| M[(Claude API)]
    M -->|tool_use blocks| L
    L -->|block.name, block.input| R
    R -->|tool_result| L
```

## Walkthrough

### Step 1: Read the file before anything is written

**Open:** `level1_loop/agent.py`, scrolled to the `TODO`.

The file has three parts:

- `TOOLS`: three descriptions (`read_file`, `write_file`, `run_shell`). This is all the model ever learns about the tools.
- `run_tool()`: the Python that actually does each one.
- `run_agent()`: the loop, which is the TODO.

Read the six numbered steps in the TODO comment. They are the level 0 diagram, written as instructions.

**Notice** two of them:

- Step 2 says to append the reply _exactly as returned_. The reply can contain thinking blocks that the API needs to get back unchanged.
- Step 6 says all the results go back in _one_ turn. The model may ask for several tools at once, and every request needs its result.

**Notice:** `messages = [{"role": "user", "content": task}]`. At the start, the whole conversation is the task you type on the command line.

### Step 2: Start Claude Code in the repo root

**Run:**

```
python -m harness.workspace
claude
```

The reset makes the test fail again. This time Claude Code starts in the repo root, not in `workspace/`, because the file it needs to edit lives in `level1_loop/`.

### Step 3: Have Claude Code write the loop

**Run:** type into Claude Code:

```
Fill in the TODO in level1_loop/agent.py. Follow the numbered steps in the comment exactly. Don't change anything else in the file.
```

**You should see:** Claude Code read the file and edit it, replacing the `raise NotImplementedError` with a loop (usually `while True:`).

Notice what just happened. An agent wrote an agent, by following six steps in a comment.

### Step 4: Read what it wrote

**Run:** type `/exit` to leave Claude Code.

**Extra demo, not in the runbook:**

```
git diff level1_loop/agent.py
```

**Notice:** find each of the six steps in the new lines. The API call. The `messages.append` with `response.content`. The `stop_reason` check. The loop over blocks that calls `run_tool()`. The single `messages.append` with all the results.

There's no magic layer. The `while True` is all it takes to turn the model into an agent. The model is stateless, so the `messages` list is the only memory it has, and it grows every turn.

### Step 5: Run your agent

One thing before we run it. This agent has no turn limit and no permission check, and every shell command just runs.

> [!WARNING]
> This agent can do real damage to your computer. `run_shell` hands whatever the model writes straight to your shell, running as you, and no code checks the command first. Something like `rm -rf ~` would go through. On a task like "fix the failing test" that's very unlikely, because the model has no reason to do it, but the model's judgment is the only thing in the way. Stick to the task in the runbook. If you want to try other tasks, do it in a container or on a machine you don't mind breaking.

**Run:**

```
python level1_loop/agent.py "Run the tests and fix whatever fails."
```

**You should see:** pretty much the same story as level 0: run the tests, read the files, write the fix, run the tests again, summarize. It fixes the same bug in about five turns. The output is a lot plainer than Claude Code's: the model's text, plus one line for each tool it asks for. A `>` line is a request, the same thing as a `⏺` line in level 0. Plain lines are the model's text. The tool results aren't printed, though the model still gets them.

**If the build stalled or the script errors:** run the finished version instead.

```
python level1_loop/solution/agent.py "Run the tests and fix whatever fails."
```

### Step 6: Compare with level 0

**Think first:** what did Claude Code do in level 0 that this agent didn't? Some answers:

- It used `Edit` where this one used `write_file`. Claude Code has a dozen tools tuned for code, and this agent has three generic ones. Same loop, better tools.
- It followed `CLAUDE.md` from the first step. This agent only found the file through `ls`, partway in.
- It could stop and ask permission before acting.

**Think first:** what's missing from this agent? (The usual answers: no limit on turns, `run_shell` runs anything with no questions asked, and there's barely a system prompt. All correct, and all level 2.)

## Takeaways

- There's no magic layer. A `while` loop is all it takes to turn a model into an agent.
- The `messages` list is the agent's only memory, and it grows every turn.
- The model decides when it's finished. The loop ends on the first reply with no tool request.
- A tool is a schema the model sees, plus a function your code runs.
- Any agent product can be read with three questions: what tools does it have, what does it do with the results, and when does it stop?

Next, level 2: this agent runs any command, never has to stop, and keeps no record. Fixing that is what a harness is for.

## Reference

### The three parts of `agent.py`

- **`TOOLS`** is a list of three descriptions: `read_file`, `write_file`, `run_shell`. Each has a name, a one-line description, and a schema for its arguments. This is all the model ever learns about the tools. It never sees the Python underneath.
- **`run_tool()`** is the Python underneath. It takes a tool name and arguments and actually does the thing: reads the file, writes the file, or runs the shell command.
- **`run_agent()`** is the loop, and it's the TODO.

A tool is nothing more than those first two things: a schema the model sees, and a function your code runs.

### What the loop has to do

The TODO comment lists six steps. Repeat until the model stops asking for tools:

1. Call the API with the model, the system prompt, the tools, and the messages so far.
2. Append the reply to the messages as the assistant's turn, exactly as returned.
3. Print any text in the reply, so you can see what the agent is saying.
4. If the reply didn't ask for a tool (`stop_reason != "tool_use"`), the model is done. Return.
5. For each tool request in the reply: print it, call `run_tool()`, and collect a `tool_result` carrying the request's id and the output.
6. Append all the collected results to the messages as one user turn. Then go around again.

Two of those steps have a reason worth saying out loud:

- **Step 2, "exactly as returned."** Current models think before they act, and the thinking comes back as blocks with signatures the API needs to see again on the next request. Rebuild the message from just the text and the next call fails.
- **Step 6, "all the results in one turn."** The model may ask for several tools in one reply. Every request needs its result, and they all go back together.

### How to read the agent's output

Here's a real run, trimmed a bit. The exact formatting depends on what Claude Code wrote, since the TODO only asks it to print the model's text and each tool request.

```
> run_shell {'command': 'python -m pytest 2>&1 | tail -50; ls'}     <- a request
> read_file {'path': 'utils.py'}                                     <- three requests, back to back
> read_file {'path': 'CLAUDE.md'}
> read_file {'path': 'test_utils.py'}
I'm fixing `slugify` in `utils.py` so it lowercases the title.       <- the model talking
> write_file {'path': 'utils.py', 'content': '"""Tiny utility ...'}  <- the fix, as a whole new file
Next I'm re-running the tests to confirm the fix.
> run_shell {'command': 'python -m pytest -q 2>&1 | tail -10'}
All 4 tests pass now. ...                                            <- no request after this, so the loop ends
I missed two steps in `CLAUDE.md`. ...
```

- **A `>` line is a request.** It's the loop printing the tool name and arguments the model asked for, right before `run_tool()` runs it. Same thing as the `⏺` lines in level 0, minus the nice formatting.
- **The results don't show.** The loop runs each tool and sends the output back to the model, but the TODO never asked it to print that output, so it doesn't. The model still sees everything. To see it too, add a `print(output)` after `run_tool()` in step 5. (`solution/agent.py` prints a short `<-` line for each result.)
- **Plain lines are the model's text.** That includes the summary at the end, which is the reply with no tool request in it.

There's no turn counter here either, so you can't see where one trip around the loop ends and the next begins. Level 2 adds that.

### The demos

| demo | where it is | what it shows |
|---|---|---|
| Claude Code fills in the TODO | in the runbook | the whole agent loop is about 30 lines, and an agent can write one |
| Your own agent fixes the failing test | in the runbook | the same behavior as Claude Code in level 0, from code you can read end to end |
| `git diff level1_loop/agent.py` | extra, not in the runbook | exactly which lines were added, to walk through against the six steps |

### The takeaways in more detail

- **There's no magic layer.** The `while True` is all it takes to turn the model into an agent. The model is stateless, so the `messages` list is the only memory it has, and it grows every turn.
- **`stop_reason != "tool_use"` is the exit condition.** The agent decides when it's finished, not you. (What could go wrong with that? Hold that thought for level 2.)
- **Append `response.content` exactly as returned.** Current models think before they act, and the thinking comes back as blocks with signatures the API needs to see again on the next request. It's also why `max_tokens` is 16000 for what ends up as a one-paragraph reply: the thinking counts.
- **Same loop, better tools.** This agent used `write_file` where Claude Code used `Edit`.
- **A tool is a schema plus a function.** The model sees the schema. Your code runs the function.
- **This agent is unguarded.** No turn limit, no permission check, barely a system prompt. Level 2 adds all three.

### If the build stalls

`solution/agent.py` is the finished version. Run that instead, and diff it against `agent.py` to see what Claude Code was about to write.

## Q&A

**Could this agent run anything in my shell? Like delete everything?**
Yes. `run_shell` passes whatever the model writes to `subprocess.run(..., shell=True)`, as you, with no check in between. The working directory is `workspace/`, but that's only where the command starts; `cd ..` or an absolute path reaches anything your user account can. `read_file` and `write_file` aren't confined in this level either. On this task the model has no reason to do harm, and its judgment is the only protection. Level 2 puts code in that gap.

**What prompt actually gets sent to the model?**
Three things, all set in `agent.py`. First, the system prompt, which is one hard-coded line near the top:

```python
SYSTEM = "You are a coding agent in a small Python project. Use your tools to complete the task, then summarize what you did."
```

Second, your task, as the first user message. It's whatever you type after the script name, so `"Run the tests and fix whatever fails."` becomes the whole conversation at the start:

```python
messages = [{"role": "user", "content": task}]
```

Third, the tool definitions in `TOOLS`: `read_file`, `write_file`, and `run_shell`, each with a one-line description and its arguments. The model reads those descriptions too, so they're part of the prompt in practice.

That's it. Every request after the first sends the same system prompt and tools, plus the conversation so far: your task, every reply from the model, and every tool result. What's _not_ in there is `workspace/CLAUDE.md` (which is why the agent only finds it through `ls`) or the longer `harness/SYSTEM.md` (that one shows up in level 2).

**Why did it read `CLAUDE.md`, and then apologize for not following it?**
Your agent doesn't load `CLAUDE.md` the way Claude Code does. Its whole system prompt is one sentence. So it ran the tests first with no project instructions at all, saw `CLAUDE.md` in the `ls` output, and decided to read it. By then it had already broken two of the rules (it ran `pytest` without `-q`, and it didn't explain its first few steps), so it followed them from then on and owned up at the end.

That's the difference between instructions in the context from the start and instructions the agent happens to find halfway through. Same file, same model, different behavior, depending on when the words showed up.

**Why does the first command run `pytest` and `ls` together?**
Every request costs a full trip around the loop, so models tend to bundle things into one shell command. Run the tests, and while you're at it, list the files. It's a reasonable move, and it's also why `run_shell` is the most powerful (and most dangerous) tool here: one request can do a lot.

**What if the model asks for two tools at once?**
It can, and it does. The three `read_file` lines in the sample run most likely arrived in one reply (level 2 prints turn numbers, and there they show up together). All of the `tool_result` blocks have to go back in a single user message, in any order. Miss one and the API returns a 400 error. That's what step 6 of the TODO is about. [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls), [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use)

**Why does the agent resend the whole conversation every turn?**
Because the API is stateless. Every request is the full transcript: system prompt, tools, and every message so far. That's why the `messages` list grows and why each turn costs a bit more than the last. Eventually the context fills up, too (Claude Code summarizes old turns when that happens). Level 2 adds prompt caching, which takes care of most of the cost. [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

**Why is `max_tokens` 16000 when the replies are a paragraph long?**
Current models think before they answer, and thinking tokens count against `max_tokens` (and get billed as output). With a small limit, the model gets cut off mid-thought or mid-tool-call. The level 2 harness also handles that case: if the model runs out of room in the middle of a tool request, it retries with a bigger limit instead of running a half-written request. [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking), [Stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)

**What are the `thinking` blocks in `response.content`?**
That's the model's reasoning. It's hidden by default (`display: omitted`), but it's still there as a block with a cryptographic signature. You have to send those blocks back unchanged on the next request, or the API rejects the conversation. That's why step 2 says to append `response.content` exactly as returned. If you ever filter blocks by type, keep `thinking` and `redacted_thinking`.

**Why custom `read_file` / `write_file` / `run_shell` tools instead of Anthropic's `bash` and `text_editor`?**
Anthropic publishes schemas for `bash`, `text_editor`, `memory`, and a few others that the model was trained on, so it uses them more reliably. This repo defines its own so you can see that a tool is nothing more than a JSON schema and a function. In a real harness, I'd use the built-in schemas wherever they fit. [Tool reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference)

**Why write the loop at all? Doesn't the SDK have one?**
It does. The Tool Runner handles the `tool_use` loop, result formatting, and retries, and the Agent SDK gives you Claude Code's whole harness as a library. Use those for real work! We write the loop once here so there's no mystery about what they're doing for you. [Tool Runner](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner), [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)

**Why does the fix rewrite the whole file?**
Because `write_file` replaces the whole file. The model sent back the entire contents of `utils.py` with one word changed. Claude Code's `Edit` tool sends just the old and new snippet instead, which is cheaper and much harder to get wrong on a big file. Tool design matters!
