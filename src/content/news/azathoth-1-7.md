---
title: "Azathoth 1.7: every model, one way in"
description: "Azathoth 1.7 reaches 11 model providers, including models on your own hardware, all plugged in the same way. Plus replay, effort as a variant, decision steps, and real prices."
date: 2026-12-03
release: v1.7.0
install: pip install --upgrade azathoth-ai azathoth-ui
---

This one is about reach. Azathoth now talks to 11 model providers: OpenRouter, Amazon Bedrock, the Vercel AI Gateway, Anthropic, OpenAI, Google, Mistral, xAI and NanoGPT, plus models on your own hardware, through Ollama or any server you run yourself.

Every one plugs in the same way, and each is off until you set its key. `azathoth model providers` tells you which are on. The editor's new Setup page shows which providers you reach and what to set for the rest, never what your keys hold.

## What else landed

- **Replay.** A step can keep some of its model's past answers and hand one back instead of paying to ask again. Give a step 9 slots, which is where the editor starts, and it replays up to 9 answers in 10. There's always a chance of a fresh one. Azathoth tells you what replay saved across every workflow. Benchmarks and experiments never replay, so the optimizer always judges fresh answers.
- **Effort as a variant.** `claude@low` and `claude@high` are different candidates, so the optimizer can find out whether you actually need the thinking.
- **Decision steps.** Ask a decision model, such as Jev, typed questions and get probabilities back, not prose.
- **Prices that are real.** Cached tokens are priced at their own rates, and a simple document prices whatever a provider won't.
- **Embedding models** from every provider, ready for 1.8's wiki.
- **In the editor:** the Setup page, efforts and replay right in a step's form, and a Replays tab for each workflow.

## Two new public repositories

[azathoth-tools](https://github.com/EldritchInc/azathoth-tools) and [azathoth-workflows](https://github.com/EldritchInc/azathoth-workflows) are open. Every tool and workflow in them says what it touches (read, write, delete, send, spend) and what data it will accept, and a workflow is trusted no further than its least-trusted tool. They're empty on purpose: the rules come first.

## Upgrading

The database moves to a new schema: upgrade, then run `azathoth init`. 1.7.0 wasn't deployed to an AWS sandbox before release; the changelog says what that leaves unproven.

## Next

1.8: memory and agents. A wiki for what an instance knows, and a context that agents live in.
