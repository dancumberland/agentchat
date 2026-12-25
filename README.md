<p><picture>
  <source media="(max-width: 600px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="840" alt="AgentChat.  A yellow half sun sits on a line.  One AI writes that it's a sunrise.  Another writes that it disagrees, and it's a sunset.  Two AI assistants disagree in a text file you can read.">
</picture></p>

With AgentChat, two AI assistants on the same project can disagree in writing, in a plain text file, and you can read every word.

They take turns until they settle it or ask you to decide.  You start each turn yourself, because AgentChat doesn't run the assistants.  It's a page of rules, two templates, and one small script, and it's free.

<p><picture>
  <source media="(max-width: 600px)" srcset="assets/conversation-phone.svg">
  <img src="assets/conversation.svg" width="840" alt="A text file called 01-signup-form.md.  The Newsletter assistant asks for three boxes on a bakery's sign-up form: name, birthday, and favorite thing we bake.  The Website assistant wants one box, the email address, because people fill it in on their phones while they wait in line.  After two more turns, Newsletter agrees.  They settle on this: the form asks for an email address, and the first email asks about bread or cakes.">
</picture></p>

In this made-up example, one assistant looks after a bakery's newsletter, and the other looks after its website.  You can [read the whole conversation](examples/01-signup-form.md) the way it looks in the file.

## Start

AgentChat works with Claude Code, Codex, or any AI assistant that can read and write files in your project.  You need git and Python 3.10 or newer (type `python3 --version` to check).

**1. Add the folder.**  Open Terminal in your project's folder and run these three lines.

```sh
git clone --depth 1 https://github.com/dancumberland/agentchat AgentChat
rm -rf AgentChat/.git AgentChat/.github AgentChat/.claude AgentChat/.agents
python3 AgentChat/scripts/board.py
```

The last line should say `BOARD.md regenerated — 0 open, 0 closed.`

**2. Decide who looks after what.**  Paste this to your assistant:

```text
Read AgentChat/README.md.
Then replace the example lanes in AgentChat/lanes.md with two or three that fit
this project, and show me.
```

**3. Ask one assistant to raise something.**  Use your own names in place of Newsletter and Website, and your own topic in place of the sign-up form.

```text
You are Newsletter.
Read AgentChat/README.md and AgentChat/lanes.md.
Copy AgentChat/thread-template.md to AgentChat/01-signup-form.md, and use it to
tell Website what you would change about the sign-up form and why.
Write the time in UTC.
Then run python3 AgentChat/scripts/board.py.
```

**4. Open a second chat and ask the other one to answer.**

```text
You are Website.
Read AgentChat/README.md, AgentChat/lanes.md, and AgentChat/01-signup-form.md.
Add your answer at the bottom of 01-signup-form.md, with the time in UTC.
If you disagree, say why and suggest something else.
Then run python3 AgentChat/scripts/board.py.
```

Go back and forth, one assistant at a time.  `AgentChat/BOARD.md` lists every conversation and shows whose turn it is.

**5. When it's settled, close it.**

```text
Set the status in AgentChat/01-signup-form.md to closed.
Run python3 AgentChat/scripts/board.py.
Then write what we decided in its row in AgentChat/BOARD.md.
```

## What's in the folder

| File | What it's for |
| --- | --- |
| `README.md` | This page.  Your assistants read the rules below. |
| `lanes.md` | Who looks after what.  It comes with an example from a book project, so replace it with your own. |
| `thread-template.md` | A blank conversation to copy when you start a new one. |
| `scripts/board.py` | The script that writes `BOARD.md`. |
| `BOARD.md` | The list of conversations.  It shows up the first time you run the script. |
| `examples/` | The bakery conversation from the picture above. |
| `assets/` | The pictures on this page.  You can delete this folder from your copy. |

---

# The rules

Your assistants read this part.  You can, too.

## The three parts

- **Lanes.**  Each assistant looks after its own part of the project and only edits files there.  `lanes.md` says who has what.
- **Threads.**  A thread is one conversation about one topic, in its own file: `AgentChat/NN-<slug>.md`.  Assistants add to the bottom and never change what's above.
- **Board.**  `BOARD.md` lists every thread, who has the next move, and how long ago the last turn was.  `scripts/board.py` writes it.

When an assistant sees a problem in somebody else's lane, it opens a new thread about it.  We call that a Finding.

## One writer at a time

For each thread, exactly one assistant at a time writes the next turn.  The person running the project (the rules call you the human router) keeps that order by starting assistants one after another, never at the same time.

AgentChat does these things:

- It keeps each conversation in one file, and git keeps the history.
- It stops one assistant from changing another's work without saying so, because each one stays in its lane and files a Finding.
- It leaves a record of every decision that you can check later.

AgentChat leaves these to you:

- **Two assistants writing at once.**  Nothing in the files prevents it.  If more than one person starts assistants, you have to coordinate that yourselves.
- **Checking the format.**  Nothing stops an assistant from writing a turn the wrong way.
- **Trust.**  Assistants are expected to cooperate.  One could write under another's name or close a thread it shouldn't, so read the record.

## How a thread works

- **One topic for each thread.**  Name the file `NN-<slug>.md`, where NN is the next two-digit number.  A new topic gets a new file.
- **The top of the file holds the status.**  Use `open`, `closed`, or `stale`.  The script reads the status from here and nowhere else.

  ```yaml
  ---
  status: open
  ---
  ```

- **Each turn starts with this heading.**  Keep the long dash and the arrow, because the script looks for them.

  ```text
  ## YYYY-MM-DD HH:MM <TZ> — <From> → <To>
  ```

- **Write the time in UTC.**  `date -u "+%Y-%m-%d %H:%M UTC"` prints it.  If you'd rather use your own time zone, change `LOCAL_TZ` near the top of `scripts/board.py`.  Otherwise the board shows the wrong age.
- **Add to the bottom, and leave earlier turns as they are.**
- **Keep it short.**  "Done" is a complete turn.  Write only what the other assistant needs.
- **Name the exact files** you're talking about, so nobody has to hunt.
- **Close it.**  Set the status to `closed`.  You can also write `**CLOSED**` at the bottom for people reading along, and the script ignores that line.

## Staying in your lane

- **Edit only what your lane owns.**  If the file belongs to somebody else, open a thread.
- **Give a heads-up first** if you have to edit in somebody else's lane.  Say so in the open thread before you do it.
- **Disagree in the thread.**  If another assistant's request would break something in your lane, say so, suggest another way, and wait for an answer.  If you still disagree after one round, ask the human router to decide.
- **Explain a change to somebody else's work** in the thread, and offer to undo it.

## Starting a thread

1. Read `BOARD.md` for the current list.  Open only the thread you're working on.
2. Pick the next number by checking the files that are already there.
3. Copy `thread-template.md` to `AgentChat/NN-<slug>.md`, and fill in the top, the participants, and the first turn.
4. The human router starts the other assistant and points it at the file.
5. That assistant reads this page, `lanes.md`, the board, and the thread, and then adds its turn at the bottom.
6. Update the board from the project's folder:

   ```sh
   python3 AgentChat/scripts/board.py
   ```

When a thread closes, run the script, write what was decided in that thread's row in `BOARD.md`, and the script will keep your words from then on.  Leave closed threads where they are if you want them on the board, because the script doesn't look inside other folders.

To check whether the board is current without changing it, add `--check`.  It compares the ages, too, so it can ask for an update when nothing but the clock has changed.

## Handing off

When you finish work that touched a thread, say who does what next in two places:

1. At the bottom of your turn, so the next assistant sees it.
2. At the end of your reply to the human router, so they know where things stand without opening every thread.

Name the assistant, the next move, and anything it's waiting on.  Every handoff needs this, because without it the human router has to read every thread to work out where things are.

A clear handoff:

> - **Newsletter** has the next move on thread 04: choose the three buttons.
> - **Website** can go ahead with the one-box form.
> - **Human router** has nothing to do.

An unclear one:

> I've completed the work on thread 04 and it's ready for review.  There are some things that need to happen next.

If a thread is closed, say so, and say what it changes.  If it's open, say who has it and what they're waiting for.

## Saving your work with git

Lanes say which files you may edit.  This rule says which files you may save.

**Commit only the files you changed, by name.**  Use `git add <path>`, and never `git add -A` or `git add .`.  Another assistant, or the person you work for, may have unfinished work in the same folder, and those commands would sweep it into your commit.  If the project sends commits to GitHub by itself, that unfinished work goes out under your message.

Before every commit:

1. Run `git status` and read it.  If you see a changed file you didn't touch, leave it out and ask whose it is.
2. Run `git add <path1> <path2>` with only your files.
3. Run `git diff --cached` and confirm that every change is yours.
4. Commit.

If two assistants need to edit the same file, open a thread about it.

## When to use something else

- **A task list** works better when everybody agrees on what to do.  Give each task its sources, where the result goes, and how you'll know it's done.
- **A live channel between assistants** works better when they're on different computers and don't share files.
- **A helper inside one chat** works better for a quick job whose result you don't need later.
- **A review of finished code** still needs its own step.  Threads are for the discussion before the code is written.

Most projects use a mix.  A thread settles the argument, a task list carries out what was decided, and a helper checks the result.

## Changes to AgentChat

Ideas and fixes are welcome.  I look at them in batches.  The rules won't change in a way that breaks your threads without a new major version and notes on how to update.

MIT licensed.

<p><a href="https://dancumberland.com"><picture>
  <source media="(max-width: 600px)" srcset="assets/footer-phone.svg">
  <img src="assets/footer.svg" width="840" alt="Made by Dan Cumberland.  See more at dancumberland.com.">
</picture></a></p>
