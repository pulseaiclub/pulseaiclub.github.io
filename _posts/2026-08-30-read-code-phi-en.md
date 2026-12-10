---
layout: post
title: Designing a Coding Agent That Makes Code Easy to Read
description: How /code, /diff, and a Mermaid diagram viewer let programmers read code, review changes, and understand system structure — right in the terminal.
author: PulseAI Club
lang: en
ref: read-code-phi
---

When you design a Coding Agent, the key question is not how much code it can generate. The question is whether a person can re-read, inspect, and understand that code at low cost. Beyond that, people also need to review the architecture and the API design, and judge whether something that should not have been introduced has been introduced.

In the past, we usually opened the project files on the left side of the IDE and kept a chat panel on the right, so that code and conversation sat in one interface. Viewing, locating, and editing all felt natural. But today more people prefer to talk to the agent in the CLI: the agent keeps running commands, editing files, and running tests. Yet when we want to re-check the code, we can only reopen the editor or fall back on scattered commands such as `cat`, `less`, and `git diff`.

This puts a distance between "letting the agent write code" and "a human understanding the code". That pain point is exactly why we support two commands in our coding agent — `/code` and `/diff` — and built a code-reading loop around them.

## `/code`: reading code

`/code` opens a full-screen code viewer.

It supports syntax highlighting, cursor movement, in-file search, jumping to a given line, and directly selecting a fragment of code.

For example:

```text
/code internal/tui/editor.go
/code internal/tui/editor.go:120
```

![phi code](/assets/img/phi-code.png)

After a file is open, use `j` and `k` to move the cursor, and `/` to search the code. When you want to hand a piece of code to the agent, press `v` to select the lines and then `a`; the selection is inserted into the chat input as a quote:

![phi code ref](/assets/img/ref.png)

This way the agent does not have to guess which piece of code you mean, and you do not have to copy and paste long blocks by hand. It looks like a small feature, but it changes the cost structure of code review.

After the agent writes code, you can locate the implementation in the current terminal, read the context, select the exact code, and hand the question back to the agent. Reading code no longer means leaving the current workflow.

## `/diff`: seeing exactly what the agent changed

`/code` answers "what does the code look like now". `/diff` answers another, more important question:

What did the agent actually change?

```text
/diff
```

It opens a full-screen Git diff review panel, where you can view working-tree changes, the staging area, and a specific commit:

```text
/diff staged
/diff HEAD
/diff @path
```

![phi diff](/assets/img/phi-diff.png)

In the diff panel you can switch between the plain view and the side-by-side view, and add annotations to specific lines. When you are done, you can hand the annotations straight to the agent and let it continue from them.

This is far more reliable than trying to recall "which file was it that changed just now?" from the chat history.

Especially when a single agent task touches many files, the diff is the most direct source of truth: it does not describe what the agent believes it did, it shows what actually changed.

Code review therefore stops being extra work outside the task and becomes part of the agent workflow.

## `/code` can now open architecture diagrams directly

Besides reading concrete code and checking changes, understanding a codebase also means seeing how the modules relate.

In this update I gave `/code` the ability to view architecture diagrams.

If a project contains Mermaid files, for example:

```text
architecture.mmd
flow.mermaid
workflow.flow
```

you can open one directly with:

```text
/code architecture.mmd
```

phi picks the diagram viewer based on the file extension, instead of opening the Mermaid source as plain text.

![phi mmd](/assets/img/phi-mmd.png)

Diagrams are rendered as Unicode graphics that fit a terminal, and they adapt to the terminal size. In other words, you can inspect project structure and module relationships without leaving the terminal, opening a browser, or starting a graphical editor.

The supported Mermaid diagram types currently include flowcharts, sequence diagrams, class diagrams, ER diagrams, state diagrams, mind maps, Git graphs, and architecture diagrams.

## Designing a code-reading loop

With those three features, you can build a loop for understanding and reviewing code quickly:

1. After the agent finishes a change, ask it to draw a Mermaid sequence diagram or architecture diagram.
2. Use that diagram as the map, and open the matching changes with `/code` or `/diff`.
3. When a change is unclear, insert a review comment with `V/I`, then add it.
4. Ask the agent to explain the code, then let it continue.

## The terminal is more than a place to run commands

CLI coding agents are fast, composable, and easy to automate. But if the terminal can only run commands and cannot help us understand code again, it is still missing something important.

The agent can generate code, edit files, run tests, and summarize results; but the person who ultimately judges whether the code is sound still needs a fast way to read the code, check the changes, and understand the structure of the system.

So I would rather the terminal in phi be a complete workspace:

- use `/code` to read the implementation;
- use `/diff` to check the changes;
- use architecture diagrams to understand how modules relate;
- select the exact piece of code and hand it back to the agent for further discussion.

AI made code generation faster, but code reading should not disappear because of it.

On the contrary: the more the agent writes, the more we need a low-cost, direct way — one that fits how programmers actually work — to read the code again.
