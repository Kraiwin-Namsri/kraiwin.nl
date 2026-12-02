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

Nobody has tested this properly. I find it hard to believe for things that live a long time, touch money or security, or have to change later. For a throwaway script, sure, go fast. [TODO Kraiwin: your own take.]

## The two questions I cannot answer yet

If simplicity is the answer, then two questions follow. I do not have the answer to either of them, and after reading around, I am not sure anyone does.

### 1. How do I build simple systems that I can actually understand?

The classics agree on more than I expected. Simple is not the same as easy. Rich Hickey made that point in "Simple Made Easy" (2011): *simple* means one thing is not tangled up with another, *easy* means it is familiar and close at hand. An AI agent makes easy things nearly free, which is exactly the trap.

What the classics say you can do:

- **Hide decisions behind small interfaces.** Parnas (1972) and Ousterhout (2018, "deep modules": a lot of functionality behind a simple interface).
- **Don't build what you don't need yet.** YAGNI. Martin Fowler adds a good warning: YAGNI only works if you also keep your code easy to change, with tests and refactoring.
- **Know which complexity is essential.** Brooks (1986): some complexity is in the problem itself, no tool removes that. The work is choosing the smaller model.
- **Tests first, so simple never means untested.** Kent Beck's four rules of simple design.

With AI I think the lever is where I put my attention. The agent can write the code, but I should be the one who owns the interfaces, the vocabulary and the *why*, and I should review the plan before I review the code. Small diffs. Ask what can be deleted.

I want to be honest here: this is expert opinion. I could not find a single controlled test of these practices with coding agents. Even a long rulebook for the agent is probably not the lever. Anthropic's own advice is to keep the CLAUDE.md short. [TODO Kraiwin: check this against what you actually do.]

### 2. How do I learn this faster?

This is the one I care about most, and the honest answer is that **nobody has a validated method for learning design judgement quickly**.

What is known comes mostly from general learning science, not from software design: try before you look, test yourself, space it out, and explain things in your own words. The one controlled study about learning to program with AI (the Anthropic one from earlier) points the same way: the people who learned were the ones who did the thinking themselves, not the ones who had an AI sitting next to them. Other studies with students found that an unrestricted chatbot improved their output but not what they learned. So output quality says little about whether I am growing.

Design judgement probably comes from living with the consequences of your design for a long time: changing it, extending it, debugging it. [TODO Kraiwin: this is where "I have never worked without AI" matters. Say what you think.]

## An experiment, instead of an answer

I do not have the answer, so here is what I could try for the next weeks. Each of these is plausible, none is proven:

- **Predict, then check.** Before accepting a change, write down which parts of the system it touches and what could break. Compare it with what happened.
- **Explain it back.** Ask the AI to explain something, then write the explanation in my own words, then let it find what I got wrong.
- **Rewrite the "how it works" from memory.** One page per tool, before I look at the code. The gaps are my cognitive debt, made visible.
- **Extend an old tool of mine** without letting the agent do the design, and watch where changes spread.
- **Review the plan with four questions:** how many concepts, what is hidden behind each interface, what is speculative, what can go.
- **Delete something every week.**
- **Do a small design without AI sometimes**, and use AI only as the reviewer afterwards.

[TODO Kraiwin: keep only what you really want to try, and say if you will report back on how it went.]

## Back to my question

Last time I asked what I bring to the table when the agents find and fix the bugs themselves.
My current answer is: understanding. Knowing what the system is for, why it is shaped like this, and what we decided not to build.
Technical debt is something an AI can help me pay down. Cognitive debt is the one only I can keep from piling up.

[TODO Kraiwin: ending in your own words.]

## Sources

- Storey, [Cognitive debt](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) (Feb 2026), and the [Triple Debt Model](https://arxiv.org/abs/2603.22106)
- Osmani, [Comprehension debt](https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/) (Apr 2026)
- Willison, [on cognitive debt](https://simonwillison.net/2026/Feb/15/cognitive-debt) (Feb 2026)
- Shen & Tamkin, [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) (Anthropic, Jan 2026)
- He et al., [Cursor adoption and code quality](https://arxiv.org/abs/2511.04427) (CMU, MSR 2026)
- Hickey, [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) (2011)
- Parnas, [On the Criteria To Be Used in Decomposing Systems into Modules](https://www.cse.sc.edu/~mgv/csce590f20/ParnasCriteria.pdf) (1972)
- Brooks, [No Silver Bullet](https://www.cs.dartmouth.edu/~cs50/Reading/NoSilverBullet.pdf) (1986)
- Ousterhout, *A Philosophy of Software Design* (2018)
- Fowler, [YAGNI](https://martinfowler.com/bliki/Yagni.html) (2015) and [Beck's design rules](https://martinfowler.com/bliki/BeckDesignRules.html)
- Anthropic, [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
