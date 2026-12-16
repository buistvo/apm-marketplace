---
name: deliver-item
description: Deliver a GitHub issue in this repository from start to finish. Reads the issue, implements it with tests, runs the project's verify command, and saves evidence for each acceptance criterion. Use when the user runs /deliver-item <issue-number>.
argument-hint: <issue-number>
---

# /deliver-item

Issue to deliver: `$ARGUMENTS`

You are delivering one GitHub issue in the current repository. Work through the steps in order. Be honest: never say something passed unless you saw it pass in this session.

## 1. Read the issue

- If no issue number was given, ask for one and stop.
- Don't assume anything about the issue. Read it carefully and ask the user to clarify anything that is unclear.
- Read it with `gh issue view <number> --json number,title,body,url`. If `gh` is missing or not signed in, ask the user to paste the issue text.
- List the acceptance criteria, numbered as in the issue.
- If there are no acceptance criteria, or some can't be checked, say so and ask the user how to proceed before changing anything.

## 2. Check the starting point

- Run `git status`. If there are uncommitted changes, stop and ask the user what to do with them.
- Read the project's stack adapter: the `evidence-adapter` block in `AGENTS.md`. Note its `setup` and `verify` commands. If there's no adapter, ask the user which command verifies the project.
- Run `setup` if the project isn't set up yet (for example, `node_modules` is missing), then `verify`. If it fails before you have changed anything, stop and report it. Don't fix unrelated problems.
- Create a branch: `git switch -c issue-<number>`.

## 3. Implement

- Make the smallest change that meets the acceptance criteria. Follow the existing code style.
- Add tests for every criterion that can be tested automatically, where and how `AGENTS.md` says tests live.
- Don't delete, skip or weaken existing tests.

## 4. Verify

- Create `.verification/issue-<number>/`.
- Run the adapter's `verify` command with its output saved: `<verify> > .verification/issue-<number>/verify.log 2>&1`. Read the result.
- If it fails, fix the problem and run it again. If it still fails after three attempts, stop and report what is failing.

## 5. Write the evidence

Write `.verification/issue-<number>/report.md` with:

- the issue title and link
- a table with one row per acceptance criterion and the columns **Criterion**, **Result**, **Evidence type** and **Evidence**
  - **Result** is `Met`, `Not met` or `Not verified`
  - **Evidence type** is `test`, `runtime` or `static`, as described in `AGENTS.md`
  - `Met` needs evidence from this session, such as a test name and file, or a line from `verify.log`; otherwise use `Not verified`
- the files you changed
- the commands you ran
- anything you couldn't verify, and why

## 6. Commit and report

- Commit the change, the tests and the evidence on the branch with the message `Deliver #<number>: <issue title>`.
- Don't push or open a pull request unless the user asks you to.
- Reply with a short summary, the acceptance-criteria table, and the path to the report.
