# Level 0: Watch the loop

**Goal:** watch Claude Code do a task and name the four steps it repeats.

_Read the intro and the walkthrough straight through. The commands are in the "Level 0" section of `RUNBOOK.md`. The reference section and the Q&A at the bottom are there for when a question comes up._

## Intro

People call Claude Code "an agent," and that word gets used for a lot of things right now. In this repo it means something specific.

A **model** on its own is text in, text out. You send it a conversation, and it sends back the next message. It can't run your tests or open a file.

An **agent** is a model plus a program that acts for it. That program is called a **harness**. It gives the model a list of tools, runs the ones the model asks for, and sends back what happened. The model does the deciding. The program does the doing.

That program is a loop, and the loop is surprisingly small:

1. Send the task and the conversation so far to the model.
2. The model replies. If it wants something done, the reply asks for a tool.
3. The program runs the tool.
4. The result goes into the conversation, and it's back to step 1.

It stops when the model replies without asking for anything.

```mermaid
flowchart LR
    A[Your task +<br/>conversation so far] --> B[Model]
    B -->|"I want to call read_file(...)"| C[Run the tool]
    C -->|tool result| A
    B -->|"plain text, no tool call"| D[Done]
```

In this level we just watch. We give Claude Code one small task and follow the loop as it goes around.

## Walkthrough

### Step 1: Start Claude Code inside the toy project

**Run:**

```
python -m harness.workspace
cd workspace
pwd
claude --verbose
```

**Check:** `pwd` should end in `/agent-game/workspace`. If you opened a new terminal since setup, run `source .venv/bin/activate` first, which puts `pytest` on the path for Claude Code's shell.

The first command resets the toy project so the failing test is back. `--verbose` shows the full tool calls and results instead of collapsing them. (Inside a session, **Ctrl+O** toggles the same view.)

**Why inside `workspace/`:** this one matters. Claude Code reads `CLAUDE.md` from the folder it starts in and from that folder's parents, never from subfolders. Started in the repo root, it won't see `workspace/CLAUDE.md`. It'll see the whole workshop instead (READMEs, `_pristine/`, the level folders) and spend its first few turns figuring out what this repo is.

### Step 2: Give it one task

**Run:** type into Claude Code:

```
Run the tests and fix whatever fails.
```

Claude Code may ask permission before it runs a shell command or edits a file. Say yes. If you've set it to auto-approve, it won't ask, and that's fine too.

### Step 3: Follow the run

**You should see:** something like this sequence of tool calls. The task is set up so there's really only one sensible path.

1. `Bash: python -m pytest -q` (one failure: `test_slugify_lowercases`)
2. `Read: test_utils.py`
3. `Read: utils.py`
4. `Edit: utils.py` (adds `.lower()`)
5. `Bash: python -m pytest -q` (all pass)
6. Final message, no tool call. The loop ends.

The details will vary. It might read both files at once, or make the edit with `sed` through `Bash` instead of `Edit`. The shape stays the same, though: run the tests, look, change, run the tests again, stop. Each numbered step is one trip around the diagram.

**As it goes,** sort each line into one of three kinds:

- A plain sentence is the model talking.
- A `⏺` line is the model _asking_ for a tool. Nothing has run yet.
- The indented text under a `⏺` line is the result Claude Code sent back.

Each `⏺` line plus its result is one trip around the diagram, so count them. The last message has no `⏺` after it. That's the exit: the model stopped asking, so the loop stopped.

**If its first move is `ls` on a folder full of `level*` directories, or it reads the top-level `README.md`,** it was started in the repo root. Quit (`/exit`), `cd workspace`, and start again. (It's also a nice little preview of level 2: same model, same task, different context, different behavior.)

### Step 4: The gap between a request and its result

Between the request and the result, Claude Code decides whether to run the command at all. With default settings that shows up as a permission prompt. With auto-approve on, it happens silently, because the settings already said yes before the model asked. Either way, the model only asked. Level 2 makes this gap visible on purpose: the harness stops and asks `allow? [y/N]` before every shell command.

**Think first:** what does the model need to know to make that second `pytest` call? (The result of the edit. That's why results get fed back into the conversation: the conversation _is_ the agent's memory.)

### Step 5: Read the instructions it was following

**Open:** `workspace/CLAUDE.md`

**Notice:** this file told it to run the tests first and to say what it's doing before each step. Claude Code loads the file into the context at startup. It's the part of the system prompt you get to control.

The mini agent in level 1 won't load this file automatically. Only Claude Code does that. The mini agent only sees it if it happens to `read_file` it. Keep that in mind for level 3, when the mini agent could edit a test instead of the code.

### Step 6: Leave Claude Code

**Run:** type `/exit`, then:

```
cd ..
```

You need to be back in the repo root for level 1.

## Takeaways

- **Every tool call is the model _asking_.** Claude Code decides whether to run it, and that gap is where permissions live.
- **The loop is four steps and one exit.** Send the conversation, get a reply, run the tool it asked for, add the result. It stops on the first reply with no request.
- **The conversation is the agent's memory.** The model keeps nothing between requests, so every result has to be fed back in.
- **`CLAUDE.md` shapes behavior.** It's instructions loaded into the context at the start, and it's the part the user controls.

Next, level 1: we saw the loop from the outside, and Claude Code's own code stayed hidden. So we build the loop ourselves.

## Reference

### Model, agent, harness

A **model** on its own is a text-in, text-out function. You send it a conversation, and it sends back the next message. It can't run your tests, open a file, or check whether its answer worked. A chatbot is a model plus a chat window: it answers, and then it waits for you.

An **agent** is a model plus a program that lets it act and see what happened. That program is called a **harness**. The program gives the model a list of tools ("you can run a shell command," "you can read a file"). When the model replies with "run `pytest`," the program runs `pytest` and sends the output back as the next message. Then it asks the model again, and keeps going until the model replies without asking for anything.

The model does the deciding. The program does the doing, and it also decides what the model is allowed to do. The program's deciding is ordinary code. It checks each request against rules you set (which tools and commands are allowed) and stops to ask you when no rule covers one, so no second model is needed.

That program is a loop, and the loop is surprisingly small. Claude Code is that loop plus a _lot_ of careful engineering around it: well-designed tools, permission prompts, CLAUDE.md files, context management.

### The three kinds of lines in the transcript

The output mixes three kinds of lines. Once you can tell them apart, you can see the loop.

```
I'll run the test suite first to see what's failing.      <- the model talking

⏺ Bash(python -m pytest -q 2>&1 | tail -40)               <- the model ASKING for a tool
  .F..                                       [100%]       <- what Claude Code ran and sent back
  FAILED test_utils.py::test_slugify_lowercases ...
  1 failed, 3 passed in 0.02s

One failure: slugify doesn't lowercase. I'll look at       <- the model again, having read the result
the source and the tests.

⏺ Bash(ls && cat utils.py test_utils.py)                   <- next request: one more trip around the loop
```

- **A `⏺` line is a request, not an action.** The model can't run anything. Its reply contains a structured message that basically says "please call the `Bash` tool with this command." The `⏺` line is Claude Code showing that request: the tool name, with the arguments in parentheses.
- **The indented text under a `⏺` line is the tool result.** Claude Code ran the command itself, captured the output, and added it to the conversation as the next message. That's the arrow from "Run the tool" back to the start of the diagram.
- **Plain sentences are the model's own text.** It writes one before each request because `workspace/CLAUDE.md` tells it to. Notice how each sentence reacts to the result just above it. It only decides what to do next after it has seen what happened.
- **The last message has no `⏺` line after it.** That's the "plain text, no tool call" exit. The model stopped asking, so the loop stopped.

So each `⏺` line plus its result is one trip around the diagram. Count them and you've counted the loop.

### The demos

| demo | where it is | what it shows |
|---|---|---|
| Claude Code fixing the failing test | in the runbook | the loop, live: request, result, next request, until a reply with no request |
| Reading `workspace/CLAUDE.md` | in the runbook | why Claude Code ran the tests first and narrated each step: a file told it to |

### If the run goes sideways

Reset with `python -m harness.workspace` from the repo root and try once more. If it does something weird, that's worth a look too. The loop is the same; the model just made a different choice. Then move on to level 1, where you build the loop yourself and it's fully under your control.

## Q&A

**So the model never actually executes anything?**
Right. The API returns a `tool_use` block, which is just a name and a JSON object of arguments. Your code (here, Claude Code) decides whether to run it and what to send back. Everything you'd call "safety" in a coding agent lives in that gap. The model only ever sees text going in and text coming out. [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)

**What exactly does the model output when it asks for a tool?**
A block of structured data inside its reply. In the raw API response it looks like this:

```json
{
  "type": "tool_use",
  "id": "toolu_01A9xK...",
  "name": "Bash",
  "input": { "command": "python -m pytest -q" }
}
```

`name` says which tool and `input` holds the arguments. Claude Code builds the `⏺ Bash(...)` line from those two fields. The `id` is there so the result can be matched to the request when it's sent back. The reply also ends with a stop reason of `tool_use`, which is how the program knows the model is waiting for a result. You'll handle these blocks yourself in level 1.

**How does Claude Code decide whether a command is allowed? Is that another model?**
No second model is needed. It's ordinary code that checks the request against rules: the tools and commands you've allowed, the ones you've blocked, and a fallback of asking you. (Claude Code also has an optional auto mode in which a separate classifier model reviews actions, but that's an extra layer you turn on.)

**Is CLAUDE.md a system prompt?**
Functionally, yes. It's project-level instructions that Claude Code loads into the context at the start of a session, from the working directory and its parents. The real system prompt belongs to Claude Code and is much longer; CLAUDE.md is the part you control. [Memory](https://code.claude.com/docs/en/memory)

**Why did it edit the file with `sed` instead of the `Edit` tool?**
Because the model picks the tool, and `Bash` can do almost anything. Claude Code offers both, and the model usually reaches for `Edit`, but not always. It's the same loop either way: a request, a result, a decision about what to do next.

**Why did it run `git diff` and get confused when the output was empty?**
`workspace/` is gitignored, so git doesn't track it and the diff is always empty. The model noticed, checked the file directly, and moved on. That's the loop doing its job: it reacts to whatever the result actually says, including results it didn't expect.

**I have auto-approve on. How do I see the "asking" part?**
You won't see a prompt, because your settings already said yes. The request and the decision still happen; they just happen instantly. The `⏺` lines are your best view of the asking, and level 2 shows the decision step on purpose.
