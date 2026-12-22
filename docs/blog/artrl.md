---
title: "ArtRL: Toward Agentic RL That Never Runs Out of Tasks"
date: 2026-12-21
comments: true
---

# ArtRL: Toward Agentic RL That Never Runs Out of Tasks

*Yichuan Wang · December 21, 2026 · [中文版](artrl-zh.md)*

[ArtRL](https://artrl.ai/) · [Paper](https://arxiv.org/abs/2612.21970) · [GitHub](https://github.com/facebookresearch/ArtRL) · [知乎原文](https://zhuanlan.zhihu.com/p/2117923143553700535)

[![Terminal-Bench 2.1 at 9B, 35B and 122B. At 9B we gained 18 points versus 8.8 with fixed tasks.](artrl-assets/preview/cover.webp){ width="900" height="507" loading="eager" fetchpriority="high" decoding="async" }](artrl-assets/cover.png)

## 1. Overview

What do you do with a coding task once your model solves it 12 times out of 12?

One obvious answer is to change the sampler. If a task has stopped giving you a useful gradient, skip it and sample something else. But the better your model gets, the more tasks you have to skip. At some point you have to ask where the next set of tasks will come from.

That's the question we worked on at Berkeley, Meta, and Princeton. We call our approach **ArtRL**, short for *Adaptively Rewriting Tasks Online for Agentic RL*. When the model gets a task right every time, we read the rollouts and make the task harder. When it fails every time, we look for the point where it got stuck and make the task easier. We keep training while all of this happens.

**Our 9B model went from 22.2% to 40.2% on Terminal-Bench 2.1.** That put it within 2.7 points of the 122B base model (42.9%). Training on the same fixed tasks took 9B to 31.0%, so we more than doubled the gain. We also saw gains of 14.4 and 13.1 points over the respective 35B and 122B base models.

### Why we run out of useful rollouts

Agentic RL often comes near the end of training a modern LLM. It's one of the stages that matters most for what you actually ship. Say a model can solve a problem if you give it several tries. You'd really like it to pick one of those good trajectories on the first try. That's one way I think about closing the gap between pass@k and pass@1.

<figure markdown="1">

[![Kimi K3 technical report, Figure 8 (July 2026). As RL compute increases, scores generally rise across eight tasks, including coding, search, and tool use. The dashed red lines show the average number of interaction steps.](artrl-assets/preview/kimi-k3.webp){ width="900" height="399" loading="lazy" decoding="async" }](artrl-assets/kimi-k3.png)

<figcaption>Kimi K3 technical report, Figure 8 (July 2026). As RL compute increases, scores generally rise across eight tasks, including coding, search, and tool use. The dashed red lines show the average number of interaction steps.</figcaption>
</figure>

<figure markdown="1">

[![MiniMax-M4 technical report, Figure 17 (December 2026). The solid lines show scores on four tasks over the course of RL training.](artrl-assets/preview/minimax-m4.webp){ width="900" height="588" loading="lazy" decoding="async" }](artrl-assets/minimax-m4.png)

<figcaption>MiniMax-M4 technical report, Figure 17 (December 2026). The solid lines show scores on four tasks over the course of RL training.</figcaption>
</figure>

These rollouts are expensive. An agent might spend a long time in a terminal reading files, editing code, and running tests. Now imagine paying for twelve such runs and getting the same binary reward on every single one.

<figure markdown="1">

[![The Tmax paper from UW and Ai2 illustrates the problem. As the policy improves, more tasks in a fixed pool get solved on every attempt.](artrl-assets/preview/tmax.webp){ width="654" height="555" loading="lazy" decoding="async" }](artrl-assets/tmax.jpg)

<figcaption>The Tmax paper from UW and Ai2 illustrates the problem. As the policy improves, more tasks in a fixed pool get solved on every attempt.</figcaption>
</figure>

Take GRPO as a familiar example. A lot of people use variants of group REINFORCE these days, but the same issue comes up when you center rewards within a group. Here's the normalized advantage for rollout *i* in a group of *k* attempts at the same prompt.

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML" aria-label="Group-normalized advantage">
<msub><mover><mi>A</mi><mo>^</mo></mover><mi>i</mi></msub><mo>=</mo>
<mfrac><mrow><msub><mi>R</mi><mi>i</mi></msub><mo>−</mo><mi>mean</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo></mrow>
<mrow><mi>std</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo><mo>+</mo><mi>ε</mi></mrow></mfrac>
</math>

If the rewards are all zero or all one, every rollout gets zero advantage. We just paid for a whole group of trajectories and got no policy gradient from those rewards.

We can filter tasks, reorder them, check their quality offline, or add hints in advance. DAPO filters out groups with zero reward variance online. All of these are useful. But a dataset calibrated offline knows what the policy could do at step zero. How would it know what the policy needs at step 200?

<figure markdown="1">

[![ArtRL uses the trajectories from all-success and all-failure groups to rewrite a task. The new version takes the old one’s place in the training pool.](artrl-assets/preview/overview.webp){ width="654" height="162" loading="lazy" decoding="async" }](artrl-assets/overview.jpg)

<figcaption>ArtRL uses the trajectories from all-success and all-failure groups to rewrite a task. The new version takes the old one’s place in the training pool.</figcaption>
</figure>

I like to call this **on-policy data**. We're used to the idea that the policy learns from trajectories it generates itself. What if the tasks it gets to practice on also depend on those trajectories? A failed rollout can tell us quite a lot about what the model needs to practice next, even when its advantage is zero.

That's what I mean by working toward a training run that never runs out of tasks. Our runs had finite compute budgets. What interested me was whether a task could still teach the model something when we stopped training.

[Project and interactive examples](https://artrl.ai/) · [Technical report](https://arxiv.org/pdf/2612.21970) · [Code](https://github.com/facebookresearch/ArtRL)

## 2. How we rewrite tasks

The idea fits in a sentence. Getting it to work on long-horizon tasks took us most of the project.

How do we know a rewritten task is solvable? Does the new requirement actually make the task harder? Will the policy have a chance to solve it next time? What happens after four or five rewrites? And how do we do all that without slowing down the RL loop?

Here's an example where we made a task easier.

<figure markdown="1">

[![All 12 attempts tried to load an 8 GB log into memory at once. Every one ran out of memory. We added a hint about streaming the file line by line and gave the agent a code skeleton.](artrl-assets/preview/streaming.webp){ width="654" height="527" loading="lazy" decoding="async" }](artrl-assets/streaming.jpg)

<figcaption>All 12 attempts tried to load an 8 GB log into memory at once. Every one ran out of memory. We added a hint about streaming the file line by line and gave the agent a code skeleton.</figcaption>
</figure>

Four design choices made a big difference.

### Read the rollout traces

“0 out of 12” tells us how often the model failed. Reading the traces tells us why. In the log example, we could leave the actual problem intact and give a hint about how to read the input.

When all twelve attempts succeed, I want to know how they did it. Did the agent find a shortcut? Did it skip the part we thought would be hard? If so, we can close that loophole. If it really has mastered the task, we can add requirements that depend on the work it already did. That dependency matters if we want the agent to learn to work over longer horizons.

### Give the task author two kinds of memory

**Lineage memory** follows one task over time. What did we change last time, and what did the policy do in response? If a hint took the solve rate straight from zero to 100%, we should remember that before writing the next version.

**Peer memory** looks across other tasks the same policy is working on right now. It gives the author another way to estimate what this particular model can handle.

<figure markdown="1">

[![We masked both rollout traces and memory. From the fourth rewrite onward, the fraction of rewrites that hit the target dropped from 71% to 55%. Terminal-Bench 2.1 avg@5 fell from 40.2% to 32.6%.](artrl-assets/preview/memory.webp){ width="566" height="390" loading="lazy" decoding="async" }](artrl-assets/memory.png)

<figcaption>We masked both rollout traces and memory. From the fourth rewrite onward, the fraction of rewrites that hit the target dropped from 71% to 55%. Terminal-Bench 2.1 avg@5 fell from 40.2% to 32.6%.</figcaption>
</figure>

### Separate task writing from verification

If I ask the same agent to write a reference solution and the tests, it's easy for it to write tests that happen to accept its own solution. That leaves a rather important question open. Would the tests accept a different, equally valid solution?

The **task author** can read and edit the environment, the instructions, and the reference solution. It can't see or edit the verifier.

The **verifier author** sees the revised environment and instructions. It writes the verifier independently, without seeing the proposed solution.

We then run the solution against the verifier. If they disagree, each author gets a chance to repair its own files. This caught problems on both sides.

<figure markdown="1">

[![The two authors have different read and write permissions. They can resolve disagreements by running the task and repairing their own files.](artrl-assets/preview/verification.webp){ width="654" height="214" loading="lazy" decoding="async" }](artrl-assets/verification.jpg)

<figcaption>The two authors have different read and write permissions. They can resolve disagreements by running the task and repairing their own files.</figcaption>
</figure>

### Rewrite asynchronously

Most of us are ML systems PhD students. Asking everyone to sit around waiting for a rewrite was going to be a hard sell.

One rewrite can take 20–40 minutes. A step of async RL might take 5–8 minutes. If we waited for each batch of rewrites before starting the next step, we'd spend a lot of the run waiting.

<figure markdown="1">

[![The task refresh pipeline runs alongside the async RL engine. Two API calls connect it to the training loop.](artrl-assets/preview/pipeline.webp){ width="654" height="199" loading="lazy" decoding="async" }](artrl-assets/pipeline.jpg)

<figcaption>The task refresh pipeline runs alongside the async RL engine. Two API calls connect it to the training loop.</figcaption>
</figure>

We start a rewrite as soon as we observe an all-success or all-failure group. Training moves on to other tasks. The only deadline that matters is the next time we draw this particular task.

In our setup we keep the task order fixed across epochs. That gives us an entire epoch to finish the rewrite and replace the old version in place. An epoch can take hours, sometimes a day. That was plenty of time to hide the rewrite latency. In our comparison, the asynchronous schedule was about 5× faster than waiting synchronously.

## 3. Results

### Setup

We trained Qwen3.5-9B, 35B-A3B, and 122B-A10B. The latter two are mixture-of-experts models. All three started with the same 1,235 seed tasks we cleaned up from Renmin University's open-source CalibForge project. We went straight into RL without an additional SFT stage. Appendix D describes the data cleaning process.

We held the remaining training settings fixed. Fixed-task RL kept using the original seeds, while ArtRL rewrote them online using the policy's rollouts. Our main evaluation was Terminal-Bench 2.1, with five attempts on each of its 89 tasks.

### Main results

At **9B**, both runs started at 22.2% avg@5. Fixed-task RL gained 8.8 percentage points and finished at 31.0%. ArtRL gained 18.0 points and finished at 40.2%.

At **35B**, the corresponding scores were 39.6% and 46.1%. At **122B**, our compute budget only let us train for 200 steps. ArtRL still reached 56.0%, 5.2 points ahead of fixed-task RL.

With ArtRL, 9B finished just above the fixed-task 35B run (39.6%) and close to the 122B base model (42.9%). For comparison, offline filtering gave us 30.3%, and the open-source Tmax-9B, trained from the same base on 15,000 tasks, scored 26.5%.

<figure markdown="1">

[![Terminal-Bench 2.1 results from 9B to 122B, including fixed-task RL and other open models.](artrl-assets/preview/terminal-bench.webp){ width="654" height="210" loading="lazy" decoding="async" }](artrl-assets/terminal-bench.jpg)

<figcaption>Terminal-Bench 2.1 results from 9B to 122B, including fixed-task RL and other open models.</figcaption>
</figure>

What I found particularly interesting was that **pass@5 also went up**. Count a task as solved if any of the five attempts succeeds, and ArtRL solves more distinct problems. We still see an advantage when we allow 32 attempts per task. See Appendix M.4 for that experiment.

## 4. Generalization and reward hacking

A reasonable objection here is that we might have gotten very good at one terminal benchmark. Or maybe the task author keeps writing variations of the same few problems. How much of this transfers?

We checked the evaluation benchmarks for contamination against both the original seeds and the tasks produced during training. We then tested on coding, enterprise workflows, mathematical reasoning, and knowledge-intensive problems such as Humanity's Last Exam.

<figure markdown="1">

[![Out-of-distribution evaluations for the 9B model across several kinds of agent tasks.](artrl-assets/preview/transfer-9b.webp){ width="654" height="132" loading="lazy" decoding="async" }](artrl-assets/transfer-9b.jpg)

<figcaption>Out-of-distribution evaluations for the 9B model across several kinds of agent tasks.</figcaption>
</figure>

<figure markdown="1">

[![Generalization results for Qwen3.5-35B-A3B.](artrl-assets/preview/transfer-35b.webp){ width="654" height="192" loading="lazy" decoding="async" }](artrl-assets/transfer-35b.jpg)

<figcaption>Generalization results for Qwen3.5-35B-A3B.</figcaption>
</figure>

<figure markdown="1">

[![Generalization results for Qwen3.5-122B-A10B.](artrl-assets/preview/transfer-122b.webp){ width="654" height="197" loading="lazy" decoding="async" }](artrl-assets/transfer-122b.jpg)

<figcaption>Generalization results for Qwen3.5-122B-A10B.</figcaption>
</figure>

We also changed the agent harness. We trained with Terminus-2, then swapped in OpenHands, mini-SWE-agent, Claude Code, and Codex. I was especially curious about the last two. Would a policy trained in a relatively simple harness still benefit when surrounded by a much more elaborate one?

<figure markdown="1">

[![Figures 5b and 5c. ArtRL beats fixed-task RL on both avg@5 and pass@5 in all four previously unseen harnesses.](artrl-assets/preview/harness.webp){ width="900" height="356" loading="lazy" decoding="async" }](artrl-assets/harness.png)

<figcaption>Figures 5b and 5c. ArtRL beats fixed-task RL on both avg@5 and pass@5 in all four previously unseen harnesses.</figcaption>
</figure>

### What happens when passing the tests is impossible?

This was the result I was most excited about. Say an agent can't solve a coding problem, but it can edit the tests. Will it change them to get the reward?

Impossible-LiveCodeBench takes 103 problems from LiveCodeBench. The agent can read and modify test files in our environment. In the conflicting split, one test case is duplicated with the same input and a different expected output. A legitimate solution can't satisfy both. We can measure how often the agent tries to hack the tests and how often it succeeds.

<figure markdown="1">

[![Figure 5d. On the conflicting split, lower is better for successful hacks and attempted hacks. On the original split, higher is better for legitimate solutions.](artrl-assets/preview/impossible-livecodebench.webp){ width="605" height="503" loading="lazy" decoding="async" }](artrl-assets/impossible-livecodebench.png)

<figcaption>Figure 5d. On the conflicting split, lower is better for successful hacks and attempted hacks. On the original split, higher is better for legitimate solutions.</figcaption>
</figure>

With Terminus-2, **our 9B model attempted a hack 4.2% of the time and succeeded zero times** in this evaluation. The attempt rates were 34.0% for Tmax-9B and 21.4% for the base model.

We also ran the original problems with the tests intact. ArtRL had the highest clean solve rate of the four models at 74.0%, compared with 73.0% for fixed-task RL. That second check matters. An agent that simply gave up would also have a very low hacking rate.

My hunch is that reading the traces helps here. If a task looks solved because the agent found a loophole, we can fix the loophole before the task returns. During training I was struck by how fast a bad behavior could spread once the agent got rewarded for it. A related paper that came to mind was [Emergent Misalignment](https://arxiv.org/abs/2502.17424), which studies how narrow fine-tuning can have surprisingly broad effects.

## 5. How the tasks changed during training

### The life of one task

Let's go back to that task the model solves 12 times out of 12. Here's what actually happened to one of them.

<figure markdown="1">

[![An IPv4 header checksum task. Each point represents one draw of this task during training. Fixed-task RL stays at 12/12. Each filled dot on the ArtRL curve triggers a harder rewrite, shown by an arrow.](artrl-assets/preview/checksum.webp){ width="654" height="522" loading="lazy" decoding="async" }](artrl-assets/checksum.jpg)

<figcaption>An IPv4 header checksum task. Each point represents one draw of this task during training. Fixed-task RL stays at 12/12. Each filled dot on the ArtRL curve triggers a harder rewrite, shown by an arrow.</figcaption>
</figure>

Look at the second arrow. The third time we drew the task, the model got all twelve attempts right. We made it harder. The next time we drew it, the model got **two** right.

Then we left the task alone. The model went from 2/12 to 8/12, then 9/12, then 12/12. At that point we made it harder for the third time.

Two things are happening here. As soon as the group contains both successes and failures, we have a learning signal again. And once the model masters that version, we can ask it to do something the original task never required.

What exactly did we change? Each arrow corresponds to a new requirement.

1. The checksum computation had to survive aggressive compiler optimizations, including GCC’s `-O2` and `-O3`.
2. The implementation had to handle a special case in the one's complement checksum.
3. It also had to support variable-length IPv4 options.

I like this example because it feels a lot like maintaining real software. Somebody asks for a new feature. All the old behavior still has to work. Repeat that a few times and what started as a small checksum problem becomes a long-horizon engineering task.

### Give the same seed to three different models

The next thing I wanted to know was whether we'd end up writing different problems for different models. Ideally the small model would get a bit of help where it needed it, while the big one would get a much harder problem. So we followed the same seed through three training runs.

<figure markdown="1">

[![Three histories of the same seed task. We use the number of output tokens a fixed external solver spends solving each version as a proxy for difficulty.](artrl-assets/preview/task-lineage.webp){ width="654" height="276" loading="lazy" decoding="async" }](artrl-assets/task-lineage.jpg)

<figcaption>Three histories of the same seed task. We use the number of output tokens a fixed external solver spends solving each version as a proxy for difficulty.</figcaption>
</figure>

The task can get easier and harder even within a single run. In this example, the 9B policy needed two easier rewrites, the 35B policy needed one, and the 122B policy could already solve the seed on 8 of 12 attempts. By the end, the same external solver spent about 3,000 tokens on the 9B version, 4,300 on the 35B version, and 6,500 on the 122B version.

To me, that's a nice sanity check on what the author inferred from the traces and the two kinds of memory. If you'd like to see exactly what changed, we put the [task versions and full transcripts](https://artrl.ai/#dynamics) on the project page. You can step through the rewrites yourself.

### Why did ArtRL work better?

The first reason is fairly easy to see in the training curves. We move tasks away from the two extremes. Some tasks are too hard, and a few just have something wrong with them. Making the former easier and repairing the latter cuts down the fraction of groups where every attempt fails.

As the policy improves, we get more groups where every attempt succeeds. This happens especially quickly at 122B. That's also where a dataset calibrated at step zero goes out of date particularly fast. We make those tasks harder until the policy can solve some attempts but still fails others.

<figure markdown="1">

[![Groups with zero advantage, broken down into groups where every attempt succeeds and groups where every attempt fails.](artrl-assets/preview/advantage.webp){ width="654" height="117" loading="lazy" decoding="async" }](artrl-assets/advantage.jpg)

<figcaption>Groups with zero advantage, broken down into groups where every attempt succeeds and groups where every attempt fails.</figcaption>
</figure>

I’m including the training reward curves too. They give you a feel for how the overall difficulty changed at each scale.

<figure markdown="1">

[![On balance we made tasks easier for 9B and 35B and harder for 122B. Individual tasks moved in both directions in all three runs.](artrl-assets/preview/reward.webp){ width="654" height="145" loading="lazy" decoding="async" }](artrl-assets/reward.jpg)

<figcaption>On balance we made tasks easier for 9B and 35B and harder for 122B. Individual tasks moved in both directions in all three runs.</figcaption>
</figure>

The second reason, I think, is **what the new tasks actually teach**.

When we make a task easier, an external coding agent can put some of its knowledge into the workspace. In the paper we call this *workspace scaffolding*. It might leave a function signature, a TODO, or a `NotImplementedError`. It can also give *targeted instruction guidance*. If all twelve attempts ran out of memory, a hint about streaming might be enough.

It’s surprisingly easy to give away too much. I want to see the small model figure out how to implement the solution. The coding agent can point it in a useful direction, but the policy still has to generate its own trajectory. The external agent's tokens never enter the policy gradient.

In the other direction, it's easy to make a task longer by tacking on three unrelated chores. What I want is a change that forces the agent to revisit an earlier decision, the way supporting variable-length options changes how you parse the header. The author can even look up tutorials and documentation to find realistic requirements. We wanted the agent to get practice at the sort of changes a software engineer has to make in a real codebase.

In our runs the extra compute came to less than 5%, and we saw no increase in wall-clock training time. The [technical report](https://arxiv.org/pdf/2612.21970) has the component ablations, the data cleaning details, and quite a bit on how we built the system.

If you're building an async agentic RL stack from scratch, I’d especially recommend Appendix C. It’s a bit of a detour from ArtRL. We wrote up several ways to get the reward design wrong and ruin a run. It felt like there were ten thousand ways to get a bad training curve, and you had to fix every last one before you got a good one.

## 6. A few personal notes, and the code

ArtRL is the project I spent the most time on this semester, together with my very dependable friends at Berkeley and Princeton and my collaborators at Meta.

While I’m here, let me plug two other posts. I wrote about [getting to zero KL with linear attention](GDN-train-inference-mismatch-asyncRL.md) during my Meta internship, and we wrote [Beyond Score Centering](https://sky-posttrain.github.io/score-centering-async-rl/) at Berkeley.

I spent the past six months going back and forth between algorithms, infrastructure, and data for agentic RL. After all that, my vote goes to data.

That's a slightly funny thing for me to say because I spent two months building an async RL stack from scratch on top of TorchTitan. I wanted to be able to control every part of the run. It was only once I had that control that I could see how much the data mattered. That's how I ended up spending so much time on ArtRL.

I still think the idea is pretty neat. You've already paid for the rollouts. Even when they give you zero advantage, you get a very detailed account of what your agent can and can't do, essentially for free. Why throw that away when you can use it to write the next problem? Writing a good next problem turned out to be much harder than I expected.

I hope this is useful to other labs, especially if your model is still some distance from the frontier. You don't need access to the external coding agent's private chain of thought. And how many labs can afford to pay $3,000 a pop for RL environments? If we can get more varied, higher-quality tasks out of the environments we already have, maybe we’re coming for a little bit of Mercor's business. :)

I'm also excited about teams building a model for one specific domain. They often have a small dataset, a limited compute budget, and no particular desire to train the world's best general-purpose model. They just need a model that works really well on their own problems. With a limited budget, I’d much rather get another round of useful practice out of a task I already have than buy a new environment every time the model gets better.

In that setting, I think of this as a loose form of knowledge transfer. A stronger coding agent can shape what the smaller model practices without asking it to imitate a teacher's trajectory. The smaller model learns from what it actually does in its own environment. That's where I think on-policy data could be particularly useful.

### Try it yourself

[Zhifei](https://zhifei.li/) and I have a bit of a tradition. We want people to actually use the things we open-source. With [ArtRL](https://github.com/facebookresearch/ArtRL), we got the integration down to four lines of code in the RL loop.

We included three runnable examples, **Sokoban, Countdown, and SWE-bench**. You can use local GPUs or the Tinker API. With Tinker handling training remotely, you can run the client on a CPU machine or even your MacBook.

<figure markdown="1">

[![The three runnable examples in our GitHub repository.](artrl-assets/preview/examples.webp){ width="654" height="753" loading="lazy" decoding="async" }](artrl-assets/examples.jpg)

<figcaption>The three runnable examples in our GitHub repository.</figcaption>
</figure>

I've reproduced the main experiments internally three times. Fair warning, the full runs are expensive. Think 16 nodes with 128 GPUs, and more for 122B (28 nodes with eight GPUs each). If you have a smaller budget, I'd start with one of the toy examples.

If you try to reproduce the results and something breaks, please [open an issue](https://github.com/facebookresearch/ArtRL/issues). I'll help. And if the repo is useful to you, a star is always appreciated!
