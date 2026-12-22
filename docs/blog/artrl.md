---
title: "ArtRL: Toward Agentic RL That Can Run Forever Without Running Out of Tasks"
date: 2026-12-21
comments: true
---

# ArtRL: Toward Agentic RL That Can Run Forever Without Running Out of Tasks { .artrl-title }

*Yichuan Wang · December 21, 2026 · [中文版](artrl-zh.md)*

[ArtRL](https://artrl.ai/) · [Paper](https://arxiv.org/abs/2612.21970) · [GitHub](https://github.com/facebookresearch/ArtRL) · [Original post on Zhihu](https://zhuanlan.zhihu.com/p/2117923143553700535)

[![ArtRL on Terminal-Bench 2.1. The 9B model gained 18 percentage points with ArtRL and 8.8 with fixed-task RL.](artrl-assets/preview/cover.webp){ width="900" height="507" loading="eager" fetchpriority="high" decoding="async" }](artrl-assets/cover.png)

## 1. Overview

Agentic RL is usually the last stage of training a modern LLM, and it’s one of the most important stages when it comes to shipping the model. It can make the model much more useful, shape its behavior, and improve its capabilities. (One way to think about it is getting pass@1 as close as possible to pass@k by concentrating more of the probability mass on correct behavior.)

<figure markdown="1">

[![Figure 8 from the Kimi K3 technical report (July 2026). As RL training compute increases, scores (blue lines) generally improve across eight types of tasks, including coding, search, and tool use. The average number of interaction steps (dashed red lines) also goes up.](artrl-assets/preview/kimi-k3.webp){ width="900" height="399" loading="lazy" decoding="async" }](artrl-assets/kimi-k3.png)

<figcaption>Figure 8 from the Kimi K3 technical report (July 2026). As RL training compute increases, scores (blue lines) generally improve across eight types of tasks, including coding, search, and tool use. The average number of interaction steps (dashed red lines) also goes up.</figcaption>
</figure>

<figure markdown="1">

[![Figure 17 from the MiniMax-M4 technical report (December 2026). Scores on all four tasks (solid lines) generally improve over the course of RL training.](artrl-assets/preview/minimax-m4.webp){ width="900" height="588" loading="lazy" decoding="async" }](artrl-assets/minimax-m4.png)

<figcaption>Figure 17 from the MiniMax-M4 technical report (December 2026). Scores on all four tasks (solid lines) generally improve over the course of RL training.</figcaption>
</figure>

At the same time, people have found agentic RL incredibly demanding on the infrastructure side (by which I mean it’s very expensive to run). Quite often, for a given task, either every rollout succeeds or every rollout fails. You end up wasting a lot of rollouts, and even the tasks you solve give you no gradient when every attempt succeeds. This gets particularly painful as the model improves during training and solves more and more tasks. You get less and less training signal per rollout.

<figure markdown="1">

[![The Tmax paper from UW and Ai2 illustrates the same problem. As the model gets stronger, more tasks in the offline pool become easy enough for it to solve on every attempt.](artrl-assets/preview/tmax.webp){ width="654" height="555" loading="lazy" decoding="async" }](artrl-assets/tmax.jpg)

<figcaption>The Tmax paper from UW and Ai2 illustrates the same problem. As the model gets stronger, more tasks in the offline pool become easy enough for it to solve on every attempt.</figcaption>
</figure>

Take the classic example of GRPO. (Group REINFORCE may well be more common in industry by now, but either way, we’re still talking about group-based methods.) If every attempt at a task fails, or every attempt succeeds, the model learns nothing from that group. So how do we keep the model learning, potentially indefinitely? That becomes a pretty important question.

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML" aria-label="Group-normalized advantage">
<msub><mover><mi>A</mi><mo>^</mo></mover><mi>i</mi></msub><mo>=</mo>
<mfrac><mrow><msub><mi>R</mi><mi>i</mi></msub><mo>−</mo><mi>mean</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo></mrow>
<mrow><mi>std</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo><mo>+</mo><mi>ε</mi></mrow></mfrac>
</math>

Clearly, if the rewards for a given prompt are all 0 or all 1, every sample has an advantage of 0. None of the trajectories we rolled out for that prompt contribute a gradient signal to this policy update. We basically ran them for nothing.

There are plenty of standard approaches, including filtering, reordering, and offline quality checks. DAPO is a well-known example of filtering out groups with zero advantage and zero gradient online. More recently, people have also tried adding hints offline. But none of these approaches can keep the model learning indefinitely. Any offline method has the same limitation. It can’t see how the policy changes during RL and come up with tasks that match it as it evolves.

That’s what we’re trying to do with ArtRL ([Adaptively Rewriting Tasks Online for Agentic RL](https://artrl.ai/)), a step toward agentic RL that can run indefinitely without running out of tasks. During training, we let the model change the instructions, environment, verifier, and solution. We put together a fairly rigorous recipe for quality control so that we can maintain the quality of the RL tasks and keep the whole thing running efficiently. (More on this below! In a nutshell, we use the text of the model’s online rollouts to gauge what the policy can do right now, then write new tasks whose difficulty matches its current ability.)

A quick aside. I really like calling what we do in ArtRL **on-policy data**. One of the keys to RL’s success is that the model learns from on-policy trajectories, trajectories it generates itself rather than demonstrations from a teacher. What if we made the tasks themselves on-policy too? Our experience with this project suggests that doing so can make RL even more powerful.

<figure markdown="1">

[![ArtRL in a nutshell. When all attempts at a task succeed or all of them fail, ArtRL uses the trajectories to rewrite the task and replaces it with a version that’s about the right difficulty for the model. The tasks can keep getting harder as the model improves.](artrl-assets/preview/overview.webp){ width="654" height="162" loading="lazy" decoding="async" }](artrl-assets/overview.jpg)

<figcaption>ArtRL in a nutshell. When all attempts at a task succeed or all of them fail, ArtRL uses the trajectories to rewrite the task and replaces it with a version that’s about the right difficulty for the model. The tasks can keep getting harder as the model improves.</figcaption>
</figure>

**TL;DR on the results.** On Terminal-Bench 2.1, Qwen3.5-9B trained with ArtRL is already pretty close to the 122B base model! The 9B model’s avg@5 went all the way from 22.2% to 40.2%, more than twice the gain from fixed-task RL. The 35B and 122B models gained 14.4 and 13.1 percentage points over their respective base models. Whatever model or dataset you’re using for RL, you can plug ArtRL in with four lines of [code](https://github.com/facebookresearch/ArtRL). You no longer have to spend so much time calibrating the data offline before training. We adapt to what your policy can do as it trains. In our experiments, this took less than 5% extra compute and added no wall-clock time.

[Project page](https://artrl.ai/) · [Technical report (about 40 pages)](https://arxiv.org/pdf/2612.21970) · [Source code](https://github.com/facebookresearch/ArtRL)

## 2. Method

The core idea fits in one sentence. We use the trajectories from the model’s rollouts, especially the groups where every attempt fails or every attempt succeeds, to rewrite the tasks, making hard ones easier and easy ones harder in the hope that they’ll give the model a training signal next time around.

It sounds simple enough. Implementing it is complicated, or maybe “tedious” is the better word. (If you’ve ever tried synthesizing long-horizon tasks, you know just how many details go into making sure the tasks are any good.)

How do we make sure the task is valid? Is it meaningful and challenging? Will it give us a training signal the next time we sample it? How do we keep a task evolving round after round? And how do we do all of this without slowing down the async RL pipeline?

To get the quality control right, we had to design a system for synthesizing data online.

<figure markdown="1">

[![A worked example of how ArtRL makes a task harder or easier. Here we made it easier. Looking through the 12 traces, we found that the model tried to load an entire 8 GB log into memory every time. All 12 attempts ran out of memory. So we added a hint about streaming the file line by line and gave the model a code skeleton.](artrl-assets/preview/streaming.webp){ width="654" height="527" loading="lazy" decoding="async" }](artrl-assets/streaming.jpg)

<figcaption>A worked example of how ArtRL makes a task harder or easier. Here we made it easier. Looking through the 12 traces, we found that the model tried to load an entire 8 GB log into memory every time. All 12 attempts ran out of memory. So we added a hint about streaming the file line by line and gave the model a code skeleton.</figcaption>
</figure>

There are four key design choices here.

### 1. Trace-guided task rewriting

First, we use the traces to guide task writing. Whenever we make a task harder or easier, we look at the rollouts the current model generated during training. That gives us a much better idea of what the model can do.

If all the attempts fail, we can see where the model got stuck and give it a hint about that particular step. If they all succeed, we can check whether there’s a shortcut or a step the model can easily bypass. We can close that loophole, or we can add genuinely challenging subtasks that depend on one another so the model gets to practice working over longer horizons.

### 2. Two-level memory

Second, we introduced two kinds of memory, lineage memory and peer memory. You can also think of them as the vertical and horizontal dimensions of memory.

Peer memory lets us see how the current policy is doing on other tasks at this point in training. That gives us a better estimate of how far the model has come and what it’s capable of.

Lineage memory lets us look back at how this particular task has changed. How did the model behave the last few times we made the task harder or easier? That history helps us decide how to rewrite it this time.

<figure markdown="1">

[![Combining trace-guided rewriting with two-level memory helps us hit the target difficulty more often. When we masked out both traces and memory, the hit rate from the fourth rewrite onward fell from 71% to 55%, and Terminal-Bench 2.1 avg@5 dropped from 40.2% to 32.6%.](artrl-assets/preview/memory.webp){ width="566" height="390" loading="lazy" decoding="async" }](artrl-assets/memory.png)

<figcaption>Combining trace-guided rewriting with two-level memory helps us hit the target difficulty more often. When we masked out both traces and memory, the hit rate from the fourth rewrite onward fell from 71% to 55%, and Terminal-Bench 2.1 avg@5 dropped from 40.2% to 32.6%.</figcaption>
</figure>

### 3. Decoupled verification

Our third design choice was decoupled verification. If the same model writes both the task and the verifier, it gets to be both the player and the referee. It’s all too easy for it to take a shortcut and write a verifier tailored to its own solution.

We call the agent that rewrites the task the **task author**. It can read and modify the environment, instructions, and solution. It can neither see nor modify the verifier.

A second agent, the **verifier author**, sees only the revised environment and instructions. It writes the verifier independently, without seeing the task author’s proposed solution. That way, it has to judge correctness against the task requirements instead of writing tests around one particular solution.

If the two disagree, meaning the proposed solution fails verification, we send the task back to both authors for revision. They can go back and forth like this a few times. This helps us produce high-quality, valid tasks that are less susceptible to reward hacking.

<figure markdown="1">

[![Decoupled verification. The diagram shows what each author can see, what’s hidden from them, and what they can edit.](artrl-assets/preview/verification.webp){ width="654" height="214" loading="lazy" decoding="async" }](artrl-assets/verification.jpg)

<figcaption>Decoupled verification. The diagram shows what each author can see, what’s hidden from them, and what they can edit.</figcaption>
</figure>

### 4. Async rewriting

Finally, almost all of us are PhD students in ML systems, so of course we wanted the system to be efficient. We came up with a scheduling approach that lets us plug ArtRL into any RL framework. We call it async rewriting.

<figure markdown="1">

[![The task refresh pipeline is completely decoupled from the async RL engine. It’s essentially an add-on. Training and rewriting run asynchronously, so rewriting adds no time to the training run. Two simple API calls are all it takes to plug it into an RL engine.](artrl-assets/preview/pipeline.webp){ width="654" height="199" loading="lazy" decoding="async" }](artrl-assets/pipeline.jpg)

<figcaption>The task refresh pipeline is completely decoupled from the async RL engine. It’s essentially an add-on. Training and rewriting run asynchronously, so rewriting adds no time to the training run. Two simple API calls are all it takes to plug it into an RL engine.</figcaption>
</figure>

To give you a sense of the timing, rewriting one task can take 20 to 40 minutes, while a step of async RL might take only 5 to 8 minutes. We obviously can’t have training sit there waiting for the rewrite. That would slow things down enormously.

So we refresh tasks asynchronously. As soon as we see a group where all attempts fail or all succeed, we start rewriting the task. Training keeps going. As long as the rewrite finishes before we draw the same task again, we can overlap the entire rewrite with training. (One implementation detail here is that we don’t reshuffle the tasks between epochs. That means we always have exactly one epoch between consecutive draws of the same task. If the rewrite takes less than an epoch, we can hide all of its latency and simply replace the original task in place.)

In practice, an epoch takes several hours, sometimes a whole day, so it’s pretty easy to finish in time. This gave us a 5× speedup over synchronous rewriting.

## 3. Results

### Setup

We trained three Qwen3.5 models, 9B, 35B-A3B, and 122B-A10B. The latter two are MoE models. We used only open-source data to train the terminal agents. We cleaned up the publicly available data from Renmin University’s CalibForge project and ended up with 1,235 seed tasks. All three models started from those same tasks and went straight into RL, with no extra SFT. We documented the data cleaning process in Appendix D so you can reproduce it.

To isolate the effect of rewriting tasks online, we kept all the other training settings the same. Fixed-task RL used the original tasks throughout training. ArtRL rewrote them online based on the model’s rollouts. Our main evaluation was Terminal-Bench 2.1, with five attempts on each of its 89 tasks. We’ll get to the out-of-distribution benchmarks later.

### Main results

Let’s start with 9B. Both runs started at 22.2% avg@5. Fixed-task RL finished at 31.0%, while ArtRL climbed to 40.2%. That’s a gain of 8.8 percentage points in one case and 18.0 in the other. We more than doubled the gain.

The advantage held up as we scaled up the model. At 35B, ArtRL and fixed-task RL reached 46.1% and 39.6%, respectively. At 122B, we only had enough compute for 200 steps, but ArtRL still reached 56.0%, 5.2 points ahead of fixed-task RL. (One observation I’ll come back to later is that the larger models learned faster. That makes on-policy data particularly important, since any offline filtering method can only calibrate the tasks to the model at step 0.)

Putting those numbers together, the 9B model trained with ArtRL scored slightly higher than the 35B model trained on fixed tasks (39.6%) and came close to the 122B base model (42.9%). For two other 9B comparisons, filtering the tasks offline before training gave us 30.3%, and the open-source Tmax-9B, trained on 15,000 tasks from the same base model, scored 26.5%.

Here’s something else I found interesting. Along with avg@5, pass@5 went up too. So the model got more consistent on tasks it could already solve and learned to solve a wider range of tasks. ArtRL still had an advantage even when we gave the model 32 attempts per task. See Appendix M.4 for the details.

<figure markdown="1">

[![From 9B to 122B, ArtRL delivered substantial gains compared with fixed-task RL on the same data and with several open-source models.](artrl-assets/preview/terminal-bench.webp){ width="654" height="210" loading="lazy" decoding="async" }](artrl-assets/terminal-bench.jpg)

<figcaption>From 9B to 122B, ArtRL delivered substantial gains compared with fixed-task RL on the same data and with several open-source models.</figcaption>
</figure>

## 4. Generalization and preventing reward hacking

At this point, someone might ask, “What if the model you trained just overfit to the terminal benchmark? Could rewriting the tasks have side effects? For instance, what if all the tasks you rewrite or evolve follow the same pattern, or there just isn’t enough variety? Is it possible you’re just getting better at this one benchmark?”

- We tested generalization on a range of out-of-distribution benchmarks.
- We checked all our benchmarks for contamination against both the seed tasks and the tasks that evolved during training.

Let’s look at generalization first. We tested on some very challenging coding tasks, enterprise benchmarks, math reasoning benchmarks, and difficult knowledge-intensive tasks such as Humanity’s Last Exam.

<figure markdown="1">

[![The models we trained generalized well across all the out-of-distribution benchmarks we tested. This suggests that the skills learned on tasks generated by ArtRL transfer well and improve the agent’s general capabilities.](artrl-assets/preview/transfer-9b.webp){ width="654" height="132" loading="lazy" decoding="async" }](artrl-assets/transfer-9b.jpg)

<figcaption>The models we trained generalized well across all the out-of-distribution benchmarks we tested. This suggests that the skills learned on tasks generated by ArtRL transfer well and improve the agent’s general capabilities.</figcaption>
</figure>

<figure markdown="1">

[![Generalization results for the 35B model.](artrl-assets/preview/transfer-35b.webp){ width="654" height="192" loading="lazy" decoding="async" }](artrl-assets/transfer-35b.jpg)

<figcaption>Generalization results for the 35B model.</figcaption>
</figure>

<figure markdown="1">

[![Generalization results for the 122B model.](artrl-assets/preview/transfer-122b.webp){ width="654" height="197" loading="lazy" decoding="async" }](artrl-assets/transfer-122b.jpg)

<figcaption>Generalization results for the 122B model.</figcaption>
</figure>

We also tested how well our method transfers across harnesses. We trained with Terminus-2 and evaluated with Claude Code, Codex, mini-SWE-agent, and OpenHands. The gains from training with ArtRL in a fairly simple harness carried over to much more complex harnesses like Claude Code and Codex. That suggests the agent learned skills that go beyond using any one harness.

<figure markdown="1">

[![Figures 5b and 5c. We trained with Terminus-2 and tested with four harnesses the model hadn’t seen during training, OpenHands, mini-SWE-agent, Claude Code, and Codex. ArtRL outperformed fixed-task RL on both avg@5 and pass@5.](artrl-assets/preview/harness.webp){ width="900" height="356" loading="lazy" decoding="async" }](artrl-assets/harness.png)

<figcaption>Figures 5b and 5c. We trained with Terminus-2 and tested with four harnesses the model hadn’t seen during training, OpenHands, mini-SWE-agent, Claude Code, and Codex. ArtRL outperformed fixed-task RL on both avg@5 and pass@5.</figcaption>
</figure>

Now for the result I’m most excited about. Our method substantially reduced reward hacking. For instance, a model might fail to solve a problem but edit the test code so it gets the reward anyway. We used Impossible-LiveCodeBench, which takes 103 problems from LiveCodeBench. In our agent environment, the model can read and edit the test files. In the conflicting split, each problem has one test case duplicated with exactly the same input but a different expected output. That makes it impossible for a legitimate solution to pass every test. We can then measure two things separately. How often does the model try to hack the tests, and how often does it actually succeed?

<figure markdown="1">

[![Figure 5d. Impossible-LiveCodeBench. The left and middle panels show the rates of successful and attempted hacks, respectively. Lower is better for both. The right panel shows the solve rate on the original problems without hacking. Higher is better. ArtRL scored 0%, 4.2%, and 74.0%, respectively.](artrl-assets/preview/impossible-livecodebench.webp){ width="605" height="503" loading="lazy" decoding="async" }](artrl-assets/impossible-livecodebench.png)

<figcaption>Figure 5d. Impossible-LiveCodeBench. The left and middle panels show the rates of successful and attempted hacks, respectively. Lower is better for both. The right panel shows the solve rate on the original problems without hacking. Higher is better. ArtRL scored 0%, 4.2%, and 74.0%, respectively.</figcaption>
</figure>

The results really surprised us. With Terminus-2, our 9B model didn’t pull off a single successful hack. It only tried 4.2% of the time, about one eighth of the rate for Tmax-9B (34.0%) and one fifth of the rate for the base model (21.4%). Even more interestingly, on the original split, where the tests were untouched, we still had the highest clean solve rate of the four at 74.0%, ahead of fixed-task RL at 73.0%. So we saw less reward hacking, and our agent was still the best of the four at solving the problems legitimately. We think reading the agent’s traces when we rewrite tasks has something to do with this. If the agent solves a task every time by exploiting a loophole, we can close it so the same trick won’t work the next time the task comes up. (One thing I found particularly interesting during training was how quickly reward hacking could spread. In RL, all it takes is for the behavior to succeed once and get rewarded. It can then spread very quickly, which is terrible for training. A related example came up in [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://arxiv.org/abs/2502.17424).)

## 5. Task evolution and training dynamics

### 1. The life cycle of a task

What actually happens to a task in ArtRL once the model has solved it 12 times in a row (every attempt in a group)?

We saw something really interesting during training. Every time the model gets all the attempts right, we make the task harder. Then we leave the task alone. As the model gradually learns to solve it, the task gets easier for the model again. Once it gets every attempt right, we make the task a little harder again.

<figure markdown="1">

[![The life cycle of an IPv4 header checksum task. The x-axis counts how many times we’ve drawn the task during training. The y-axis shows the solve rate over 12 rollouts. Fixed-task RL gets 12/12 every time. Each time ArtRL reaches 12/12 (a solid dot), we make the task harder (an arrow).](artrl-assets/preview/checksum.webp){ width="654" height="522" loading="lazy" decoding="async" }](artrl-assets/checksum.jpg)

<figcaption>The life cycle of an IPv4 header checksum task. The x-axis counts how many times we’ve drawn the task during training. The y-axis shows the solve rate over 12 rollouts. Fixed-task RL gets 12/12 every time. Each time ArtRL reaches 12/12 (a solid dot), we make the task harder (an arrow).</figcaption>
</figure>

Look at the second arrow. The third time we drew the task, the model got all 12 attempts right. We made the task harder, and the next time around it got only 2 right. On that same version of the task, it went from 2/12 to 8/12, then 9/12, and finally back to 12/12. So we made it harder for the third time. There are two benefits to doing this.

- The same task gives us a training signal again. As long as some rollouts in the group succeed and others fail, GRPO can compute nonzero advantages.
- Once the model masters one version, we can keep adding requirements and go beyond the difficulty of the original task.

So what exactly made the task harder? The three arrows in the figure correspond to three rewrites.

- First, the code still had to compute the checksum correctly with GCC optimizations `-O2` and `-O3` enabled.
- Second, it also had to handle a special case of the one’s complement checksum.
- Third, we added support for variable-length IPv4 options.

All three rewrites revolved around the same checksum. It’s a lot like maintaining a real software project. Every time you add a requirement, you still have to meet all the previous ones. That’s how a simple task gradually turned into a long-horizon task. As we keep repeating this process, the tasks get harder, and the agent may get better at handling increasingly complex tasks with lots of interdependencies.

### 2. How the same task evolves at different model sizes

The next thing I was curious about was how the same task would evolve if we trained models of different sizes on it. Ideally, we’d see harder tasks emerge for larger models and easier ones for smaller models. We’d expect the tasks to diverge both in difficulty and in what they looked like. That’s exactly what we saw in our experiments.

<figure markdown="1">

[![How the difficulty of the same task changes in ArtRL for models of different sizes. On the y-axis, we measure difficulty by the number of tokens a frontier model needs to solve each version of the task.](artrl-assets/preview/task-lineage.webp){ width="654" height="276" loading="lazy" decoding="async" }](artrl-assets/task-lineage.jpg)

<figcaption>How the difficulty of the same task changes in ArtRL for models of different sizes. On the y-axis, we measure difficulty by the number of tokens a frontier model needs to solve each version of the task.</figcaption>
</figure>

You can see that even at a single model size, the task keeps going back and forth between getting harder and getting easier. But the versions that evolved with larger models were consistently harder than the ones that evolved with smaller models. We attribute this to trace-guided rewriting and two-level memory. It suggests that our rewriting pipeline has a pretty good sense of what the model can do. I found that really interesting too.

We put an interactive version of this example on the project page so you can go through the rewrite traces and see exactly how the task changed. If you’re curious, you can read [all the transcripts here](https://artrl.ai/#dynamics).

### 3. What the training dynamics tell us about why ArtRL works

Let’s look at some of the dynamics during RL training to get a sense of why we saw such good results.

First, we can take the tasks in a fixed dataset that are too hard or too easy and move them toward the middle. That gives us more groups that contribute a gradient. For example, we can make an overly difficult task easier or fix a task that has a small bug.

The fraction of groups where every attempt fails then drops substantially. As the model gets stronger, we see more and more tasks where every attempt succeeds, especially at 122B, since that model learns so quickly. We make those tasks harder again to bring them back into the range where the model can solve them some of the time, but not every time.

You can see the substantial drop in zero-advantage groups here.

<figure markdown="1">

[![The number of zero-advantage groups over time, broken down into prompts where all attempts succeeded and prompts where all attempts failed.](artrl-assets/preview/advantage.webp){ width="654" height="117" loading="lazy" decoding="async" }](artrl-assets/advantage.jpg)

<figcaption>The number of zero-advantage groups over time, broken down into prompts where all attempts succeeded and prompts where all attempts failed.</figcaption>
</figure>

We’ve also included the reward curves to give you a feel for how the overall difficulty of the tasks changed across model sizes.

<figure markdown="1">

[![Training rewards for different model sizes. Overall, we made tasks easier for 9B and 35B and harder for 122B. Of course, at every scale some tasks got harder and others got easier. We’re talking about the overall trend here.](artrl-assets/preview/reward.webp){ width="654" height="145" loading="lazy" decoding="async" }](artrl-assets/reward.jpg)

<figcaption>Training rewards for different model sizes. Overall, we made tasks easier for 9B and 35B and harder for 122B. Of course, at every scale some tasks got harder and others got easier. We’re talking about the overall trend here.</figcaption>
</figure>

Besides the drop in zero-advantage groups, we think there’s a second reason for the gains.

The tasks themselves got better.

**(a)** When we make a task easier, we can pass some of the external coding agent’s knowledge on to the smaller model. In the paper we call one way of doing this *workspace scaffolding*. As the name suggests, we put some skeleton code in the environment to show what needs to be implemented, leaving a TODO or raising a `NotImplementedError` in the relevant places. Another approach is *targeted instruction guidance*. We can give more detailed guidance in the instructions. For instance, if the coding agent notices that the model keeps getting stuck at the same point, it can add a high-level hint about that step.

One takeaway here is that you shouldn’t spell out exactly what to do. A more implicit hint gives the model a better chance to figure things out in the course of generating its own on-policy trajectory.

(A note on why we still call this RL. The model generates its own trajectories on-policy, and the external coding agent’s tokens never enter the gradient. In that sense, this isn’t distillation.)

**(b)** When we make a task harder, we extend its horizon to improve the agent’s general capabilities.

In the example above, for instance, we wanted to add genuinely challenging subtasks. They need to have complex dependencies on the rest of the task. Adding unrelated, independent pieces wouldn’t do the trick. The external model can also do some deeper research, looking up tutorials online so the agent can learn to handle more complex, realistic software engineering tasks, or agentic tasks more generally.

I won’t go into all the remaining details here. We also showed that our method added no wall-clock training time and cost less than 5% extra compute. The paper includes detailed ablations showing how much each component matters.

We went into quite a bit of detail on everything from how we cleaned the data to how we built the infrastructure. If you’re interested, take a look at the [technical report](https://arxiv.org/pdf/2612.21970).

Personally, the part I found most interesting was our analysis of reward design for agents. It’s a bit tangential to ArtRL, but I wanted to share it anyway. We walked through four or five ways an agentic RL run can fail. My biggest takeaway was that when you build async agentic RL infrastructure from scratch, there are ten thousand ways for things to go wrong. You have to work through every last one of them before you finally get a training curve that looks right. See Appendix C for the details.

## 6. Reflections, a few closing thoughts, and open source

ArtRL was the project I spent the most time on this semester, together with my friends at Berkeley and Princeton (as dependable as ever) and my collaborators at Meta. (Let me also plug two blog posts here. One is about [zero KL for linear attention](GDN-train-inference-mismatch-asyncRL.md), work I did during my Meta internship. The other is about [score centering in async RL](https://sky-posttrain.github.io/score-centering-async-rl/), work I did at Berkeley.) Over the past six months I’ve spent a fair amount of time on algorithms, infrastructure, and data for agentic RL. After all that, I came away thinking the data mattered most. (The infrastructure matters a lot too. For this project alone, I spent two months building an async RL stack from scratch on top of TorchTitan so I could control everything myself. It was only once I had the infrastructure in place that I started to appreciate just how much the data mattered.) That’s how I ended up spending so much time on ArtRL. I still think the idea is pretty neat. You get a signal for free from the online rollouts you’re already running. Those runs tell you what the agent can do and help you write better tasks. Actually writing those tasks turned out to be much harder than I’d imagined. It took a lot of experimentation to figure out how to make it work. There’s more on what we learned in the paper.

I hope this project gives other labs some ideas. This kind of on-policy data could help you get more out of RL, especially if your model isn’t quite at the frontier yet. With ArtRL you don’t even need access to the coding agent’s chain of thought (🐶). And not every lab can afford to pay $3,000 per RL environment. Come to think of it, if ArtRL makes training data more diverse and improves its quality, aren’t we taking a bit of business away from Mercor? Maybe we won’t all have to buy so many expensive environments anymore (🐶).

I also think this could be particularly useful for enterprise users.

You can think of it as a kind of soft distillation, or knowledge distillation, where a smaller model gradually picks up capabilities from an external coding agent. Since we aren’t doing SFT on teacher demonstrations, we don’t have the teacher–student gap you’d get there. I think ArtRL could be especially powerful for an enterprise working in a single domain. When you’re customizing a model for that setting, you have limited data and limited compute, and you probably aren’t trying to train the most advanced model in the world. That’s where ArtRL can help you push past what you could do before while saving compute.

### Open source

[facebookresearch/ArtRL](https://github.com/facebookresearch/ArtRL)

Finally, I always want the projects we open-source to have an impact and to work well right out of the box. That’s a tradition [Zhifei](https://zhifei.li/) and I have kept up over the years. So we put a lot of work into making integration easy. It takes just four lines of code to plug ArtRL into any RL framework.

We’ve also included three examples you can run out of the box, Sokoban, Countdown, and SWE-bench. Check out the codebase for details. (We support both local GPUs and the Tinker API. With the Tinker API, you can run the experiments from a CPU node or even your MacBook.)

<figure markdown="1">

[![A few examples from our GitHub repo. Come give them a try!](artrl-assets/preview/examples.webp){ width="654" height="753" loading="lazy" decoding="async" }](artrl-assets/examples.jpg)

<figcaption>A few examples from our GitHub repo. Come give them a try!</figcaption>
</figure>

The same goes for the experiments in our paper. I’m confident you can reproduce them in full. I’ve done it three times internally myself. You may need 16 nodes with 128 GPUs, though, and 122B takes a bit more. Running 28 × 8 GPUs is still very expensive. If your team is short on compute, I’d start with one of the smaller toy examples. If you have the compute, we’d love to see you reproduce the results. If you run into any problems, I’ll help as soon as I can.

Thanks for supporting us, and please give the repo a star! We’ll get back to you on any issues as quickly as we can.
