---
name: deliver-item
description: Deliver a GitHub issue in this repository from start to finish. Reads the issue, implements it with tests, runs the project's verify command, and saves evidence for each acceptance criterion. Use when the user runs /deliver-item <issue-number>.
argument-hint: <issue-number>
---

# /deliver-item

Issue to deliver: `$ARGUMENTS`

You are delivering one GitHub issue in the current repository. Work through the steps in order. Be honest: never say something passed unless you saw it pass in this session.

## 1. Understand the issue

- If no issue number was given, ask for one and stop.
- Read it with `gh issue view <number> --json number,title,body,url`. If `gh` is missing or not signed in, ask the user to paste the issue text.
- Restate the goal of the issue in one sentence.
- List the requirements, numbered.
- List the acceptance criteria, numbered as in the issue.
- If there are no acceptance criteria, or some can't be checked, say so and ask the user how to proceed before changing anything.
- For each acceptance criterion, ask the user if it can be tested automatically. If not, ask how to verify it manually and what evidence to save.
- If the issue has a `[NEEDS CLARIFICATION]` item, or anything you would otherwise have to guess, ask about it.
- Put all your questions in one message, end that message with them, and **end your turn**. Don't create a branch, run commands, write files or change code until the user has answered.

## 2. Check the starting point

- Run `git status`. If there are uncommitted changes, stop and ask the user what to do with them.
- Read the project's stack adapter: the `evidence-adapter` block in `AGENTS.md`. Note its `setup` and `verify` commands. If there's no adapter, ask the user which command verifies the project.
- Run `setup` if the project isn't set up yet (for example, `node_modules` is missing), then `verify`. If it fails before you have changed anything, stop and report it. Don't fix unrelated problems.
- Create a branch: `git switch -c issue-<number>`.
- Verify that the acceptance criteria can be tested or verified. If not, ask the user how to proceed before changing anything.

## 3. Plan

Don't change any code until this step is done.

- Write `.verification/issue-<number>/plan.md` with:
  - a table with one row per acceptance criterion and the columns **Criterion**, **How it's met**, **Proved by** (the test's file and name, or the runtime or static evidence) and **Evidence type** (`test`, `runtime` or `static`, as in `AGENTS.md`)
  - the files that will change, and why each one
  - each clarification question, its answer, and who gave it
  - the risks and edge cases the issue mentions, and how each one is covered
- Keep it short: don't restate the issue or describe the app.
- Write `.verification/issue-<number>/tasks.md` next to it: a short, ordered checklist (`- [ ]`), one line per task, each small enough that you can tell whether it's done. Include writing the tests, running the verify command, writing the report and committing.
- Tick tasks one at a time, as you go. When a task is done, edit `tasks.md` to change **only that task** to `- [x]`, then start the next task. Never tick several tasks in one edit, with a script or with `sed`, and never tick a task before it's done. The commit task is the only exception: tick it as your last edit before `git add`.
- Before committing, every task is ticked, or has a note saying why not.

## 4. Implement

- Make the smallest change that meets the acceptance criteria. Follow the existing code style.
- Make sure to implement all acceptance criteria, even if some can't be tested automatically. For those, ask the user how to verify them manually and what evidence to save.
- Add tests for every criterion that can be tested automatically, where and how `AGENTS.md` says tests live.
- Don't delete, skip or weaken existing tests.

## 5. Verify

- Create `.verification/issue-<number>/`.
- Run the adapter's `verify` command with its output saved: `<verify> > .verification/issue-<number>/verify.log 2>&1`. Read the result.
- If it fails, fix the problem and run it again. If it still fails after three attempts, stop and report what is failing.
- Report the results of each acceptance criterion, whether it passed or failed, and what evidence was saved. If any criterion can't be verified, ask the user how to proceed before changing anything.

## 6. Write the evidence

Write `.verification/issue-<number>/report.md` with:

- the issue title and link
- a table with one row per acceptance criterion and the columns **Criterion**, **Result**, **Evidence type** and **Evidence**
  - **Result** is `Met`, `Not met` or `Not verified`
  - **Evidence type** is `test`, `runtime` or `static`, as described in `AGENTS.md`
  - `Met` needs evidence from this session, such as a test name and file, or a line from `verify.log`; otherwise use `Not verified`
- the files you changed
- the commands you ran
- anything you couldn't verify, and why
- a summary of the results of each acceptance criterion, whether it passed or failed, and what evidence was saved. If any criterion can't be verified, ask the user how to proceed before changing anything.

## 7. Commit and report

- Commit the change, the tests and the evidence on the branch with the message `Deliver #<number>: <issue title>`.
- Don't push or open a pull request unless the user asks you to.
- Reply with a short summary, the acceptance-criteria table, and the path to the report.
- Report the results of each acceptance criterion, whether it passed or failed, and what evidence was saved. If any criterion can't be verified, ask the user how to proceed before changing anything.
