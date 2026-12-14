---
layout: post
title: "Why I Don't Think Coding Agents Need a Memory Feature"
description: Project knowledge belongs in an auditable repository, not in an implicit, automatically extracted, hard-to-roll-back general-purpose memory module.
author: PulseAI Club
---

I strongly agree with Mario, the author of the Pi coding agent: **your code repository is the best memory feature.**

By saying that coding agents do not need a "memory feature," I mean they do not need an implicit, automatically extracted, unauditable general-purpose memory module. I do not mean that they should reject context. Here is how I see it, based on Phi's experience.

## 1. Phi's prompt is small, but `Agents.md` can be rich

When it comes to the system prompt, Phi follows the same approach as Pi. We do not make the prompt extremely large or add layers of constraints. Instead, we take a YOLO approach: trust the model's own capabilities and let it try things in an environment where the results can be verified. In practice, this has worked well. Models are already capable enough and come with many rules built in; continuing to pile on more instructions only makes conflicts more likely.

So our prompt explains only two things: which tools are available in Phi, and the practical usage patterns and boundaries of those tools.

Phi supports `Agents.md`. In my view, it is more important than any prompt: it provides your project's context, conventions, and memory. Documentation also composes well, so you can use `Agents.md` to tell the agent where to look for more knowledge. For example, you can ask it to read `doc/project-layout.md` when it needs to understand the project.

Keep the project highly modular and give each module its own documentation. This is an established software engineering practice, and it remains useful today. A module document explains that module's responsibilities and rules. It gives the model a reliable direction to follow.

That is why Phi's prompt consists entirely of "minimal tool instructions + `Agents.md` guidance." This makes Phi an agent tailored to your project. The more prompts you add, the more opportunities there are for conflict: the project defines one set of rules, the system prompt defines another, and the model has rules built in as well. These three layers can easily pull in different directions.

![phi project docs](/assets/img/phi-doc-project.png)

In practice, this combination of a minimal prompt and a clear project structure allows Phi to achieve remarkably broad results from a very small amount of prompting.

At the repository level, you can do a few concrete things:

- Create an `Agents.md` as the main entry point for project context and conventions;
- Establish a clear project structure and document it in `doc/project-layout.md`;
- Keep the project highly modular, with one document for each module under `doc/`. These documents are more useful than a memory module.

## 2. Phi has sub-agent capabilities

When a model has access to sub-agents, it can delegate the work of assembling context. This is especially visible with GPT models. The model can ask a sub-agent to explore the project, find evidence for a request or proposal, and locate relevant lines of code without filling the parent context with all of that exploration. The parent agent then receives the context that is most relevant to the task.

If everything is pushed into the main agent, the model can easily lose its way and even claim success when it has not actually finished the work.

## 3. Third-party memory systems are often just stale, incomplete databases

The documents under `doc/` are not vague guesses about the model's past experience. They are explicit entry points to project facts. How the project runs, how its directories are organized, and what its key constraints are can all be read directly from the repository and its documentation. Rather than asking the agent to remember, I would rather make sure it can look things up and verify them.

When you add a memory feature, you may find that you have not really added a memory module. You have added an incomplete database.

It may become stale, contradictory, incorrect, or noisy in retrieval. In the end, it can introduce a second source of truth. Code, documentation, tests, and tool feedback can be audited, diffed, and rolled back; implicit memory modules are often impossible to verify. For a coding agent, **the important thing is not to let it remember things that cannot be verified.**

If this idea interests you, try the Phi agent: `pulseaiclub/phi`.
