---
title: Cognitive debt is what I'm actually scared of
date: 2026-12-02T20:00:00+01:00
draft: true
---

In my [last post](/blog/agentic-engineering/) I said agentic engineering makes me scared. I said I do not trust what I build and that I do not feel as connected to it as I used to.
I did not have a name for that feeling. Now I do: **cognitive debt**.

## Technical debt lives in the code. Cognitive debt lives in your head.

Technical debt is the mess in the code: duplication, hacks, things you promised to clean up. You can see it, run a linter on it, and put it on a list.

Cognitive debt is different. It is the gap between the system that exists and the system that you and your team actually understand. Margaret-Anne Storey wrote about this in February 2026 and argued it may be a bigger threat than technical debt, because it lives in people instead of in the code. Her example is a student team that got stuck, not because the code was messy, but because nobody understood the design anymore.
Addy Osmani calls a close cousin "comprehension debt": how much code exists versus how much of it any human really understands.

I recognise this. [TODO Kraiwin: add one concrete moment at KernBouw where a thing worked, but you could not explain why or how.]

## Is there evidence, or is it just vibes?

A bit of both, and I want to be honest about that.

**What is measured.** Anthropic ran a randomized trial with 52 developers who had to learn a new Python library. The group that used an AI assistant scored about 17% lower on a quiz afterwards, and the biggest gap was in debugging. They were also not significantly faster. The people who did well asked the AI conceptual questions, or generated code and then asked for an explanation. The people who just delegated the writing did worst.
Be careful with this one: it was a one-hour session, one library, and a chat assistant instead of an agent. Anthropic sells a coding tool, but they published a result that is not flattering to blind delegation.

A Carnegie Mellon study of about 800 GitHub projects that adopted Cursor found a short speed-up in the first months, followed by lasting increases in static-analysis warnings and code complexity. It is observational and it only covers open-source projects and one tool.

**What is not measured.** Nobody has measured cognitive debt in a real team over time. Storey's story, Simon Willison writing that he lost his own mental model of a project he built by prompting, my own feeling: these are plausible and they line up with the experiments, but they are anecdotes.

## The strongest counter-argument

Maybe it does not matter. If the AI can explain, refactor and rewrite the system whenever I ask, why would I need to hold it in my head? Speed wins.

I do not think this has been tested properly, and I find it hard to believe for things that live a long time, touch money or security, or have to change later. For a throwaway script, sure, go fast. [TODO Kraiwin: your own take.]

## So is simplicity the new scarce thing?

My bet is yes, with a caveat. Carson Gross put it nicely: "LLMs are incapable of fear of complexity, and are prolific coders." Code is cheap now. Understanding is not. So the person who can keep a system small enough to understand has the advantage.

What that could look like (these are ideas from the literature and my own guesses, not tested practices):

- **Small diffs.** A change should be small enough that you can actually review it.
- **Write down the why.** Specs, decisions and intent live next to the code. Storey calls the missing version of this "intent debt".
- **Tests as the contract.** Necessary, but not enough. Osmani points out that tests cannot cover what nobody specified.
- **Delete things.** Make removing code a goal, not an accident.
- **Use the AI to understand, not only to produce.** Generate, then ask it to explain.
- **Don't confuse speed with progress.** A fast feature that nobody understands is borrowed time.

Simplicity does not repay the cognitive debt you already have. For that you have to read, rebuild the mental model, or rewrite.

## Back to my question

Last time I asked what I bring to the table when the agents find and fix the bugs themselves.
My current answer is: understanding. Knowing what the system is for, why it is shaped like this, and what we decided not to build.
Technical debt is something an AI can help me pay down. Cognitive debt is the one only I can keep from piling up.

[TODO Kraiwin: ending in your own words, and what you are going to try.]

## Sources

- Storey, [Cognitive debt](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) (Feb 2026), and the [Triple Debt Model](https://arxiv.org/abs/2603.22106)
- Osmani, [Comprehension debt](https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/) (Apr 2026)
- Willison, [on cognitive debt](https://simonwillison.net/2026/Feb/15/cognitive-debt) (Feb 2026)
- Shen & Tamkin, [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) (Anthropic, Jan 2026)
- He et al., [Cursor adoption and code quality](https://arxiv.org/abs/2511.04427) (CMU, MSR 2026)
- Gross, [Code is Cheap(er)](https://htmx.org/essays/code-is-cheap/) (Jun 2026)
