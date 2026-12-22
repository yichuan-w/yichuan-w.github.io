---
title: "ArtRL：迈向无限运行、永不枯竭的 Agentic RL"
date: 2026-12-21
comments: true
---

# ArtRL：迈向无限运行、永不枯竭的 Agentic RL { .artrl-title }

*Yichuan Wang · 2026 年 12 月 21 日 · [English](artrl.md)*

[ArtRL](https://artrl.ai/) · [Paper](https://arxiv.org/abs/2612.21970) · [GitHub](https://github.com/facebookresearch/ArtRL) · [知乎原文](https://zhuanlan.zhihu.com/p/2117923143553700535)

[![ArtRL 在 Terminal-Bench 2.1 上的表现。9B 模型提升了 18 个百分点，固定任务 RL 提升了 8.8 个百分点。](artrl-assets/preview/cover.webp){ width="900" height="507" loading="eager" fetchpriority="high" decoding="async" }](artrl-assets/cover.png)

## 一、Overview

Agentic RL 一般是 modern LLM 训练中的最后一个环节，也是 model deliver 最关键的一个环节。它可以非常好地帮助你提升 model 的 usability，帮助 model shape model 良好的行为，以及提高模型的能力（就是把 pass@k 压到 pass@1，对模型的正确行为的 distribution 进行一个 sharpen。）

<figure markdown="1">

[![Kimi K3 技术报告（2026 年 7 月），图 8。随着 RL 训练算力增加，模型在代码、搜索、工具使用等八类任务上的得分（蓝线）整体提高，平均交互步数（红色虚线）也随之增加。](artrl-assets/preview/kimi-k3.webp){ width="900" height="399" loading="lazy" decoding="async" }](artrl-assets/kimi-k3.png)

<figcaption>Kimi K3 技术报告（2026 年 7 月），图 8。随着 RL 训练算力增加，模型在代码、搜索、工具使用等八类任务上的得分（蓝线）整体提高，平均交互步数（红色虚线）也随之增加。</figcaption>
</figure>

<figure markdown="1">

[![MiniMax-M4 技术报告（2026 年 12 月），图 17。随着 RL 训练推进，四个任务的得分（实线）整体上升。](artrl-assets/preview/minimax-m4.webp){ width="900" height="588" loading="lazy" decoding="async" }](artrl-assets/minimax-m4.png)

<figcaption>MiniMax-M4 技术报告（2026 年 12 月），图 17。随着 RL 训练推进，四个任务的得分（实线）整体上升。</figcaption>
</figure>

但与此同时，人们还是发现 Agentic RL 在 infra 上异常困难（这里的意思是，它在 infra 上的开销特别大）。rollout 经常会出现全部解决或者全部做不出来的情况（这时候就会浪费特别多的 rollout，并且解出来的题目不会提供任何的 gradient），尤其是随着训练中模型能力的上升，能解出来的题越来越多。这时候（per rollout） training signal 就会越来越少。

<figure markdown="1">

[![来自 UW 和 AI2 的 paper Tmax也说明了这个问题：模型能力的上升可以导致模型越来越强，offline pool里面的 task 越来越容易被全部解决。](artrl-assets/preview/tmax.webp){ width="654" height="555" loading="lazy" decoding="async" }](artrl-assets/tmax.jpg)

<figcaption>来自 UW 和 AI2 的 paper Tmax也说明了这个问题：模型能力的上升可以导致模型越来越强，offline pool里面的 task 越来越容易被全部解决。</figcaption>
</figure>

因为在最经典的 GRPO（这里当然业界最为常用的方法可能已经变成 group reinforce，但是毫无疑问都还是 group-based 的方法）中，如果一些 task 全部都无法解决，或者全部都已经解决，模型无法学到任何事。如何解决这样的行为，让模型可以持续地学习，甚至无限地运行下去，就成了一个非常重要的问题。

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML" aria-label="Group-normalized advantage">
<msub><mover><mi>A</mi><mo>^</mo></mover><mi>i</mi></msub><mo>=</mo>
<mfrac><mrow><msub><mi>R</mi><mi>i</mi></msub><mo>−</mo><mi>mean</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo></mrow>
<mrow><mi>std</mi><mo>(</mo><msub><mi>R</mi><mn>1</mn></msub><mo>,</mo><mo>…</mo><mo>,</mo><msub><mi>R</mi><mi>k</mi></msub><mo>)</mo><mo>+</mo><mi>ε</mi></mrow></mfrac>
</math>

显然，如果同一个 prompt 下的 reward 全是 0 或者全是 1，每个 sample 的 advantage 就都是 0。这个 prompt 下 rollout 出来的每一条 trajectory 都没能给这次策略更新提供梯度信号，算是白跑了。

传统的方法有很多，包括 filter，包括 reorder，包括一些 offline 的 quality check。当然，最经典的 DAPO 中也有 online 进行 zero gradient、zero advantage 的 group 的 filtering。最近也有一些 offline 加上一些 hint 的办法，但是没有任何一种办法可以让模型无限持续地学习下去。所有的 offline 方法都不能感知模型在 RL 运行中 policy 的变化，来提出相适应的题。

至此，我们想要提出了一套方案，朝着可以无限运行、永不枯竭的 Agentic RL 这个目标迈进：ArtRL（[Adaptively Rewriting Tasks Online for Agentic RL](https://artrl.ai/)）。我们在运行中可以让模型自由地改变其中的 instruction、environment verifier 和 solution，并且提出了一套严谨控制模型质量的 recipe（细节在后文！一句话概括就是根据model online textual level rollout feedback 来衡量当前model capability 然后造出新的task adapts its difficulty to the policy’s current ability），来保证这个 method 能很好保证RL task quality、从 infra perspective 都能非常好地运行。

插播一句：我很喜欢把ArtRL 这种 Paradigm 叫做 on-policy data。RL 成功的关键来自于模型可以学习 from on-policy trajectory（是模型自己生成的 trajectory，而不是 teacher 的 demonstration）。但是我们如果把 task 也弄成 on-policy task 或者 on-policy data，我们这个 project 的证明，这会让 RL 更加的 powerful。

<figure markdown="1">

[![ArtRL 方法简略图：所有全部被解决的，以及全部没有完成的 task，ArtRL 都会根据他们的 trajectory 拿去 rewrite，最后生成难度适中的题，替换掉原来的 task ，新的题会适应模型的难度，无限攀登。](artrl-assets/preview/overview.webp){ width="654" height="162" loading="lazy" decoding="async" }](artrl-assets/overview.jpg)

<figcaption>ArtRL 方法简略图：所有全部被解决的，以及全部没有完成的 task，ArtRL 都会根据他们的 trajectory 拿去 rewrite，最后生成难度适中的题，替换掉原来的 task ，新的题会适应模型的难度，无限攀登。</figcaption>
</figure>

结果TLDR：在 Terminal-Bench 2.1 上，用 ArtRL 训完的 Qwen3.5-9B，表现已经和 122B 基座模型相差无几了！9B 的 avg@5 从 22.2% 一路涨到 40.2%，涨幅是固定任务 RL 的两倍多，35B 和 122B 也分别比各自的基座模型高出 14.4 和 13.1 个百分点。可以对任意的 data、任意的 model 做 RL 训练，只要加上 4 行我们这样的代码 plug in（[GitHub](https://github.com/facebookresearch/ArtRL)）。至此，你的 RL 训练再也不用在 offline 阶段对 data 做大量的 calibration。我们可以自适应地贴合你 policy model 的 capability，并且在我们的实验中没有拉长训练时间（具体而言，小于 5% 的 compute cost 以及 zero 的 wall clock time 的 overhead）。

[项目主页](https://artrl.ai/) · [技术报告（约 40 页）](https://arxiv.org/pdf/2612.21970) · [源代码](https://github.com/facebookresearch/ArtRL)

## 二、方法

核心的 idea 一句话概括就是：我们可以根据 model rollout 产生的 trajectory，特别是全部失败以及全部成功的 trajectory，rewrite 出新的题（过难的题目改简单，过简单的题目改难），希望他们下一轮可以对模型训练产生 signal。

但是这句话，这个 idea 说起来简单，实现起来却很复杂，或者说非常繁琐（如果做过 long horizon task 合成的朋友，一定都知道了，其中要考虑的细节还是非常多的。如何保证 long horizon task 的 quality）。

我们如何保证题目是 valid 的？我们如何保证题目是 meaningful、有难度的？我们又如何保证下一轮的题目是能够产生信号的？我们又如何保证 task 是一次一次不断进化的？ 我们又如何保证这个方法不影响 async RL pipeline 的 efficiency？

为此，我们需要设计一个online data synthesis 的 system 来保证这些 task 的 quality control。

<figure markdown="1">

[![一个 working example：ArtRL 怎么把题改难或改简单？这次改简单。我们看了 12 条 trace，发现模型每次都想把 8 GB 日志一次性读进内存，结果全都 OOM。于是我们在新题里加了 hint，提示逐行流式读取，还给了代码骨架。](artrl-assets/preview/streaming.webp){ width="654" height="527" loading="lazy" decoding="async" }](artrl-assets/streaming.jpg)

<figcaption>一个 working example：ArtRL 怎么把题改难或改简单？这次改简单。我们看了 12 条 trace，发现模型每次都想把 8 GB 日志一次性读进内存，结果全都 OOM。于是我们在新题里加了 hint，提示逐行流式读取，还给了代码骨架。</figcaption>
</figure>

这里面有四个关键的设计。

### 1. Trace-guided task rewriting

首先是做 trace-guided 的 task writing。这里的意思是说，当我们改难或者改简单的时候，我们要看一下 online model 产生出的 rollout。这能帮助我们对 model 的 capability 有一个比较好的理解。

当都 fail 的时候，我们可以知道它哪里卡住了，并且给出相对应的提示。如果都解决了，我们可以发现这个题是不是有 shortcut，或者发现某一步这个 model 能轻松绕过。我们可以想着修补这里的补丁，或者说把这个题目加上非常多 meaningfully 难的任务，或者说那种不独立的、又相互 dependency 的任务，让模型锻炼 long horizon 的能力。

### 2. Two-level memory

第二个是 two-level memory。我们这里引入了 lineage memory 以及 peer memory 两个概念，其中你也可以叫它们 horizontal memory 和 vertical memory。

其中，peer memory 可以看此时此刻这个 policy model 在其他 task 上的情况，来知道模型已经训练到哪种程度了，可以对 model 的 capability 有个更好的估计。

Lineage memory 可以看这道题在历史上的改变。历史上的改难或者改简单造成了怎么样的行为，让这次改写有更好的历史上的估计。

<figure markdown="1">

[![Trace-guided 改写和 two-level memory 结合起来，改题更准。把 traces 和 memory 同时 mask 掉，第 4 轮起，改写命中率从 71% 降到 55%，TB 2.1 avg@5 也从 40.2% 降到 32.6%。](artrl-assets/preview/memory.webp){ width="566" height="390" loading="lazy" decoding="async" }](artrl-assets/memory.png)

<figcaption>Trace-guided 改写和 two-level memory 结合起来，改题更准。把 traces 和 memory 同时 mask 掉，第 4 轮起，改写命中率从 71% 降到 55%，TB 2.1 avg@5 也从 40.2% 降到 32.6%。</figcaption>
</figure>

### 3. Decoupled verification

我们第三个引入的叫做 decoupled verification。为了防止一个 model 自己既能出题又能出 verifier（就是既当裁判又当运动员的场景），我们提出了 decoupled verification，防止自己出现 shortcut（就是自己 propose 的 verifier 正好为自己的 solution 准备）。

首先，负责改题的 agent 叫 task author。它可以看到并改写 environment、instruction 和 solution，但看不到也不能修改 verifier。

然后，另一个 agent 叫 verifier author。它只看改写后的 environment 和 instruction，独立写出 verifier，看不到 task author 提出的 solution。这样，verifier 就得根据题目要求来判断答案对不对，而不是照着某一种解法写测试。

如果 verify 一个 solution，两者不能 agree 的话，就是提出的 solution 不能通过 verify 的话，我们又会把这个过程打回去，让他们两个重新写，然后 back and forth 弄好几回。这样就可以保证我们出来的 task 是 high quality 并且 valid 的，并且不太会被 reward hack。

<figure markdown="1">

[![decoupled verification 图里面讲了 task author 可以看到、不能看到、可以写的部分，以及 verifier author 可以看到、不能看到、可以写的部分。](artrl-assets/preview/verification.webp){ width="654" height="214" loading="lazy" decoding="async" }](artrl-assets/verification.jpg)

<figcaption>decoupled verification 图里面讲了 task author 可以看到、不能看到、可以写的部分，以及 verifier author 可以看到、不能看到、可以写的部分。</figcaption>
</figure>

### 4. Async rewriting

最后，因为我们基本都是 ML system 的 PhD，我们当然希望我们的系统是 efficient 的。我们引入了一种高效的 schedule 方法，可以把 ArtRL plug in 到任何的 RL framework。我们叫做 async rewriting。

<figure markdown="1">

[![我们的 task refresh pipeline 也是完全解耦在 async RL engine 上，相当于就是外部挂了一个挂件。训练跟 rewrite 可以异步进行，不会增加任何的训练开销。我们的 API 只有简单的两个，就可以 plug in 到任何的 RL engine 里。](artrl-assets/preview/pipeline.webp){ width="654" height="199" loading="lazy" decoding="async" }](artrl-assets/pipeline.jpg)

<figcaption>我们的 task refresh pipeline 也是完全解耦在 async RL engine 上，相当于就是外部挂了一个挂件。训练跟 rewrite 可以异步进行，不会增加任何的训练开销。我们的 API 只有简单的两个，就可以 plug in 到任何的 RL engine 里。</figcaption>
</figure>

具体而言，一个 task 的 rewrite 可能需要 20 分钟到 40 分钟，但是一步 async RL run 可能只要 5 到 8 分钟。我们这时候肯定不能让它干等着呀，这样的训练速度就会大大降低。

我们的方案就是做了这个 async task refresh。我们只需要在 model 出现 all fail 或者 all solve 的时候，observe 这样的行为，然后就开始 rewrite。与此同时，训练根本不停止。只要下一轮这个 task 被取到之前 rewrite 结束，就可以完美地 overlap rewrite 跟 training 的过程。（细节上来说，我们每个 epoch 之间不会做 task 的 shuffle，所以每个 task 被取到之间的间隙永远是一个 epoch 的 time。这时候，只要 rewrite 的时间比一个 epoch 时间短，就可以做到完美的 overlap，新 rewrite 的 task 直接会被 in-place update 到原来的那个 task 的位置上。）

这样的话，只要你一个 epoch 的时间大于 write 的时间，就可以轻松完成。现实中，一个 epoch 都是几个小时甚至一天，所以我们可以轻松达到这点。这样算下来，我们比 sync 的方法能有 5 倍的加速。

## 三、结果

### Setup

我们训了三组 Qwen3.5，分别是 9B、35B-A3B 和 122B-A10B，后两个是 MoE。训练 terminal agent 用的都是开源数据。我们从人大的 CalibForge 项目里清洗出了 1,235 道种子题（全部都是能获得的open source data），三组模型都从这批题出发，直接做 RL，没有额外做 SFT。具体怎么洗数据，论文附录 D 里都写了，方便大家复现。

为了看清在线改题到底有没有用，我们把其他训练设置都保持一致。Fixed-task RL 一直用这批原题，ArtRL 则根据模型的 rollout 在线改题。主评测用 Terminal-Bench 2.1 的 89 道题，每题跑 5 次，后面再看 OOD benchmark。

### 主结果

先看 9B。同样从 22.2% 出发，Fixed-task RL 的 avg@5 最后到了 31.0%，ArtRL 则一路涨到 40.2%。算下来，一个涨了 8.8 个百分点，一个涨了 18.0 个百分点，增幅翻了一倍多。

模型做大之后，这个优势还在。35B 上，ArtRL 和 Fixed-task RL 分别跑到了 46.1% 和 39.6%。122B 因为算力有限，我们只训了 200 步，ArtRL 也跑到了 56.0%，比 Fixed-task RL 高 5.2 个百分点。
（我们后面可以聊到，有一个 insight 是：越大的模型，它学得越快，所以这种 on-policy 的 data 显得格外重要，因为你任意 offline filter 的办法只能 calibrate 到 step 0 的结果。）

把这几组结果放在一起看，ArtRL 训出来的 9B 已经略高于用固定任务训练的 35B（39.6%），也接近 122B 基座的 42.9%。同样是 9B，训练前先做 offline filtering 跑到了 30.3%，用同一基座、在 1.5 万道题上训练的开源 Tmax-9B 是 26.5%。

还有一点我觉得很有意思。除了 avg@5，pass@5 也提高了。也就是说，模型在原来会做的题上更稳了，还能解出更多不同的题。即使每道题给 32 次机会，ArtRL 的优势依旧，具体见论文附录 M.4。

<figure markdown="1">

[![从9B到122B model 在ArtRL上都有很好的提升，相比于用同样的data做的fixed RL 以及一些开源的model](artrl-assets/preview/terminal-bench.webp){ width="654" height="210" loading="lazy" decoding="async" }](artrl-assets/terminal-bench.jpg)

<figcaption>从9B到122B model 在ArtRL上都有很好的提升，相比于用同样的data做的fixed RL 以及一些开源的model</figcaption>
</figure>

## 四、Generalization 和防止 Reward Hacking

但是这时候有人就问了：“你万一这个训出来的 model 只是 overfit 到 terminal benchmark 上怎么办？或者说，你改出来的题会不会有什么副作用啊？就是比如说，我们这个rewrite或者说evolve出来的 task 都有固定的 pattern，或者说不够 diverse？或者只是刷这个 benchmark，有没有这种可能？”

- 我们用一系列的 OOD 的 benchmark 来证明了这一点。
- 我们所有的 benchmark 和 training task seed data，以及 evolve 出来的 data，都做过 decontamination 的检查。

我们先看一下 generalization 的情况。
我们测试了一些非常难的 coding task、一些 enterprise benchmark、一些 math reasoning benchmark，以及 Humanity Last Exam 这种非常难的 knowledge-intensive 的 task。

<figure markdown="1">

[![我们训出来的 model 在所有的 OOD 的 benchmark 上都能有很好的 generalization 。证明了 ArtRL 做出来的 task 有很好的泛化性，提升了 general 的 agentic 的能力。](artrl-assets/preview/transfer-9b.webp){ width="654" height="132" loading="lazy" decoding="async" }](artrl-assets/transfer-9b.jpg)

<figcaption>我们训出来的 model 在所有的 OOD 的 benchmark 上都能有很好的 generalization 。证明了 ArtRL 做出来的 task 有很好的泛化性，提升了 general 的 agentic 的能力。</figcaption>
</figure>

<figure markdown="1">

[![35B 模型泛化性测试](artrl-assets/preview/transfer-35b.webp){ width="654" height="192" loading="lazy" decoding="async" }](artrl-assets/transfer-35b.jpg)

<figcaption>35B 模型泛化性测试</figcaption>
</figure>

<figure markdown="1">

[![122B 模型泛化性测试](artrl-assets/preview/transfer-122b.webp){ width="654" height="197" loading="lazy" decoding="async" }](artrl-assets/transfer-122b.jpg)

<figcaption>122B 模型泛化性测试</figcaption>
</figure>

同时，我们也测试了我们这个 method across harness 的能力。我们是在 Terminus 2 这个 harness 上训，并且我们把它放到 Claude Code、Codex、MiniSWE Agent、OpenHands 等不同 harness 下测试。
结果发现，在很简单的 harness 上训练 ArtRL 的 gain 也可以泛化到非常复杂的 harness，比如 Claude 和 Codex 上，证明了我们 ArtRL 带来的是 general agentic capability 的提升，而不是只是学会用了某个 harness。

<figure markdown="1">

[![图 5b、5c｜在 Terminus-2 上训练，换到没见过的 OpenHands、mini-SWE-agent、Claude Code 和 Codex 上测试，ArtRL 的 avg@5 和 pass@5 都高于固定任务 RL。](artrl-assets/preview/harness.webp){ width="900" height="356" loading="lazy" decoding="async" }](artrl-assets/harness.png)

<figcaption>图 5b、5c｜在 Terminus-2 上训练，换到没见过的 OpenHands、mini-SWE-agent、Claude Code 和 Codex 上测试，ArtRL 的 avg@5 和 pass@5 都高于固定任务 RL。</figcaption>
</figure>

然后，非常有意思，也就是我最 exciting 的一点是，我们这个 method 能大幅减少 reward hacking。举个例子，题没做出来，model 却把测试代码改了，让自己拿到了 reward。我们用的 Impossible-LiveCodeBench 从 LiveCodeBench 里选了 103 道题。在我们的 agent 环境里，模型能读也能改测试文件。conflicting split 里，每道题都把一个测试用例复制了一份，输入完全一样，期望输出却不一样。这样一来，正常解法不可能通过所有测试。我们就能分开看两件事：模型有多频繁地尝试 hack，以及有多少次真的 hack 成功了。

<figure markdown="1">

[![图 5d｜Impossible-LiveCodeBench。左、中两项分别是成功和尝试 hacking 的比例，越低越好。右侧是正常题目上不靠 hacking 的通过率，越高越好。ArtRL 的三项结果分别为 0%、4.2% 和 74.0%。](artrl-assets/preview/impossible-livecodebench.webp){ width="605" height="503" loading="lazy" decoding="async" }](artrl-assets/impossible-livecodebench.png)

<figcaption>图 5d｜Impossible-LiveCodeBench。左、中两项分别是成功和尝试 hacking 的比例，越低越好。右侧是正常题目上不靠 hacking 的通过率，越高越好。ArtRL 的三项结果分别为 0%、4.2% 和 74.0%。</figcaption>
</figure>

结果也非常出乎意料。在 Terminus-2 下，我们的 9B 模型一次都没 hack 成功，尝试率也只有 4.2%，大约是 Tmax-9B（34.0%）的八分之一、base model（21.4%）的五分之一。更有意思的是，在没有改动测试用例的 original split 上，我们不靠 hack 的通过率仍然是四组里最高的，达到 74.0%，超过了 Fixed-task RL 的 73.0%。也就是说，reward hacking 少了，agent 正常解题的能力在这组对比里还是最强的。我们觉得这跟改题时会读 agent 的 trace 有关。如果发现一道题它全部被解决，但是是由于钻了空子，我们会修复这个缺口，并且阻止这样的行为，因为下次遇到这道题的时候，它就会更新。（其中，我个人在训练过程中发现比较有意思的一点是，reward hack 的行为其实会大量蔓延。在 RL 中，它只要成功了一次，它得到了奖励，这样不好的行为就会大量地蔓延。这对 RL 的训练是极其不利的。 比如类似的例子在这里也有说过：Emergent Misalignment，[Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://arxiv.org/abs/2502.17424)）

## 五、Task 演化与训练动态

### 1. 一个 task 的生命周期

一道题，如果模型已经连续做对了 12 次（一个 group 中所有都做对），它到底会在 ArtRL 中发生什么样的现象呢？

我们在 ArtRL 的训练里看到了一个很有意思的现象。每次模型把一道题做得全对，我们就把题改难。接下来，题目没变，但模型慢慢学会了，这道题对它来说又变简单了。等它再次全做对，我们就再加一次难度。

<figure markdown="1">

[![一个 IPv4 首部校验和 task 的生命周期。横轴是训练中第几次抽到这道题，纵轴是 12 次 rollout 的通过率。Fixed-task RL 每次都是 12/12。ArtRL 每次达到 12/12（实心点），就把题改难一次（箭头）。](artrl-assets/preview/checksum.webp){ width="654" height="522" loading="lazy" decoding="async" }](artrl-assets/checksum.jpg)

<figcaption>一个 IPv4 首部校验和 task 的生命周期。横轴是训练中第几次抽到这道题，纵轴是 12 次 rollout 的通过率。Fixed-task RL 每次都是 12/12。ArtRL 每次达到 12/12（实心点），就把题改难一次（箭头）。</figcaption>
</figure>

看图里第二个箭头。第 3 次抽到这道题时，模型 12 次全做对了。我们把题改难，下一次就只做对了 2 次。接下来，同一个版本从 2/12 一路涨到 8/12、9/12，最后又回到 12/12。于是我们第三次把题改难。这样做有两个好处。

- 同一道题又能提供训练信号了。只要一组 rollout 里有对有错，GRPO 就能算出非零的 advantage。
- 模型学会一个版本后，我们还可以继续加需求，突破原题的难度上限。

那这道题具体是怎么变难的？图里的三个箭头，分别对应三次改写。

- 第一次，代码在 GCC 开启 -O2 和 -O3 优化后，仍然要算对 checksum。
- 第二次，还得处理反码校验和（one’s complement checksum）的特殊取值。
- 第三次，再加上对变长 IPv4 选项（IP options）的支持。

这三次改写都围绕同一个 checksum 展开。就像维护一个真实的软件项目，每次加需求，之前的要求也得继续满足。一个原本很简单的 task，就这样一步步变成了一个 long-horizon task。如此循环往复，题目会越来越难，并且 agent 也许会在越来越复杂、dependency 很强的任务上去增强自己的能力。

### 2. 同样的一个 task，在不同 size 的 model 下变化的历史

接下来我比较好奇的就是：同样一个 task，如果在不同的 model size 下，它们的题目演化会有什么样的不同呢？Ideally，我们应该发现，更大的 model 会产生出更难的题，而更小的 model 会产生更简单的题。它们有一些难度上的分化，出来的题目形态也各不相同。我们的实验也恰好证明了这一点。

<figure markdown="1">

[![同一道题在不同 size 的 model 下，在 ArtRL 中难度变化的曲线。y-axis 是用一个模型、一个 frontier 模型需要 solve 这道题的 token 数量来 measure 这个题的难度。](artrl-assets/preview/task-lineage.webp){ width="654" height="276" loading="lazy" decoding="async" }](artrl-assets/task-lineage.jpg)

<figcaption>同一道题在不同 size 的 model 下，在 ArtRL 中难度变化的曲线。y-axis 是用一个模型、一个 frontier 模型需要 solve 这道题的 token 数量来 measure 这个题的难度。</figcaption>
</figure>

这个图中我们可以看到，每个题在同样 model size 上，它也是在变难跟变简单之间不断跳动。但是，大 model evolve 出来的题永远比小 model 更难。我们把这个归功于我们比较好的 trace-guided 的 rewrite 以及 two-level 的 memory，证明我们改题的 pipeline 对于 model 的 capability 有比较好的 estimation。这也是非常有意思的观察。

这里例子的详细改写的 trace 和题目的变化信息，我们都在主页中有可交互的展示。大家感兴趣的话，可以点击自行仔细查看。在[项目主页](https://artrl.ai/#dynamics)可以看到 all transcripts。

### 3. 从训练动态看 ArtRL 为什么有效

我们先来看一下 RL 过程中的一些 training dynamics，去 get 一下为什么我们有这么好的效果。

首先，第一点就是，我们可以把 fix task 中过难或者过简单的题往中间移动。这样的话，有 gradient 的组就会越来越多。比如，太难的题或者那种本身有点小错误的题，我们都会把它改简单，或者说修复好。

这时候，all failed 组的比例就会大幅下降。然后，随着模型的能力变强，all solved 题的数量是越来越多的，尤其是 122B，因为它学得特别快。但是，我们这时候会把那些被 solved 的题再加难回来，让它又落入这种能部分解决但又不能全部解决的区间。

我们可以看到，我们 zero advantage group 在这里是大幅下降的。

<figure markdown="1">

[![Zero Advantage Group 数量的变化，其中我们分离了 all solved 和 all failed prompt 的数量。](artrl-assets/preview/advantage.webp){ width="654" height="117" loading="lazy" decoding="async" }](artrl-assets/advantage.jpg)

<figcaption>Zero Advantage Group 数量的变化，其中我们分离了 all solved 和 all failed prompt 的数量。</figcaption>
</figure>

同样，我们也附上了 reward 的变化，让大家稍微感受一下题目整体难度的变化 across different sizes of models。

<figure markdown="1">

[![Training reward 在不同 size model 的变化。整体而言，对于 9B 和 35B，我们是把题目的难度降低了；对于 122B，我们是整体变难了。当然实际过程中题目都是有些变难、有些变简单的，这里只是整体而言。](artrl-assets/preview/reward.webp){ width="654" height="145" loading="lazy" decoding="async" }](artrl-assets/reward.jpg)

<figcaption>Training reward 在不同 size model 的变化。整体而言，对于 9B 和 35B，我们是把题目的难度降低了；对于 122B，我们是整体变难了。当然实际过程中题目都是有些变难、有些变简单的，这里只是整体而言。</figcaption>
</figure>

除了更少的 zero advantage group，

我们的第二个原因归功于题目 quality 的变高，

（a）包括可以在变简单那个方向，把外部 coding agent 的 knowledge inject 到小模型里面。在 paper 里，我们叫做workspace scaffolding，然后（顾名思义，就是在 environment 里面给环境打上一些 skeleton，比如告诉他们需要写什么环境，以及哪些地方写 to do 或者写 not implement error），以及 target instruction guidance，就是在 instruction 里面给他们一些 detailed guidance，比如我们 coding agent 发现它老是卡在哪里，我可以在 instruction 里面给它们一些 high-level 的 guidance。

注意，这里一个 takeaway 是不能直接把要做什么写进去，而是 implicit 地提示它，这样更多能激发出他们 on-policy trajectory 自己产生出来的能力。

（注意：这里不是 distillation，因为模型的 trajectory 还是自己 on-policy generate 的。我们叫这个仍然是 RL，因为外部 coding agent 的 token 不进入 gradient。）

（b）在把题目变难的方向就是让 task 变得更加 long horizon，提高 agent general 的 capability。

比如，在上面的例子中，我们要加入一些 真正有难度的任务，并且不能是那种独立的、和前面整体任务 non-relevant 的，需要有复杂的 dependency 让这道题变难。与此同时，我们外部 model 还可以进行一些 deep research，去网上搜索一些 tutorial，让模型能学到更加复杂、更加真实世界的 software engineer，或者 in general 的 agentic task。

其他更进一步的内容在这里也就不 cover 了。我们还证明了我们的方法不会增加任何 wall clock time 的 training，只有小于 5% 的 compute cost，并且论文中也有详细的 ablation 证明每个 component 都非常重要。

除此之外，在文章中，我们还进行了非常详细的分析，包括数据怎么洗、infra 怎么构建。如果感兴趣，可以看我们的 technical report。

其中，我个人认为最有意思的还是我们做了一些 agentic reward 设计的分析。虽然跟 ArtRL 这个 project 关系不是很大，但我也同时想 share 出来。我们分析了四五种可以让你 agentic RL fail 的例子。最大的感悟就是当你从头构建 async agentic RL 的 infra，里面有一万种方法可以让你 fail。最后，只有把所有都 solve 了，才能引领向一条成功的 curve。详细细节可以见 Appendix C。

## 六、感想和后记，以及开源

ArtRL 是我和伯克利还有普林斯顿的小伙伴（永远靠谱的合作者），以及 Meta 的合作者，在这个 semester 花的时间做的最多的一个项目。（在此之外，可以推销一下两个 blog，是之前在 Meta Intern 做的：第一个 [Linear Attention Zero KL](GDN-train-inference-mismatch-asyncRL.md) 的 blog，以及在伯克利做的一个关于 [Async Score Centering](https://sky-posttrain.github.io/score-centering-async-rl/) 的 blog）这个半年也广泛地接触了 Agentic RL 中的算法、infra 和数据，但是最后搞了半天，发现还是数据最重要（不过，infra 同样也很重要。为了这个项目，我花了两个月的时间，自己 from scratch 搭了一个基于 TorchTitan 的async RL infra， 才能做到所有事情都自己可控。不过在 infra 完成之后，数据的重要性才慢慢凸显），所以也就花了很多的时间研究 ArtRL 这个 project（整体而言，这个 idea 还是感觉比较 neat 的。可以从免费的 online rollout 中拿到 signal，从这些 pivot run 中感知 agent 的 capability，同时造出更好的题。不过，造题的过程远远比我想象的难。具体的 take away 或者更多信息可以看 paper 中，其中也是经历了非常多的探索，才发现最后能把它弄 work 的窍门）。

希望这个项目可以给很多Lab 一些启发。这种 on-policy data 的形式可以让你的 RL 更上一层楼，尤其是你的 model 如果还不是最 frontier 那一层的话。并且ArtRL 这种方法不需要 access coding agent 任何的 CoT（doge），然后，也不是所有的 lab 都付得起 $3,000 一条的 RL environment 的。甚至从本质上来说，ArtRL 让训练的 data 更加 diverse，更加 high quality，何尝不是抢 Mercor的生意呢？大家再也不需要去购置大量昂贵的 environment 了（doge）。

另外，我个人觉得，对于 enterprise 来说，这个方法还是非常管用的。

我们可以用类似这种 soft distillation，或者叫 knowledge distillation 的形式，把外部 coding agent 的 capability 以非常和谐的方式内化到小的 model 上。注意，不是 SFT，我们这里不会有任何 teacher-student 的 gap。ArtRL 在这种 single domain enterprise user 上一定能发挥出非常 power 的力量。Enterprise customization model：一方面数据有限，另一方面算力有限，并且他们也不希望训出最 frontier 的 model。这时，ArtRL 就是一种突破上限、节约算力的很好的方法。

### 开源

[facebookresearch/ArtRL](https://github.com/facebookresearch/ArtRL)

最后，由于每个 project 我都希望它在开源上有很强的影响力（这是我和 [Zhifei](https://zhifei.li/) 一贯以来的传统），以及 out of box 可以非常好地被使用，我们也做了非常好的 integration。只要 4 行代码，就可以 integrate 到任意的 RL framework。

我们也提供了 3 个开箱即用的 example，大家可以 check 我们的 codebase for more detail。其中，这个推箱子/ countdown 还有 SWE bench 的 example 也是都能开箱即用的。（支持本地 GPU 以及 Tinker 的 API。有 Tinker 的 API，你就算在一个 CPU node 上也可以完成我们的实验，甚至是本地的 MacBook）

<figure markdown="1">

[![我们 GitHub 的一些 example，欢迎来玩。](artrl-assets/preview/examples.webp){ width="654" height="753" loading="lazy" decoding="async" }](artrl-assets/examples.jpg)

<figcaption>我们 GitHub 的一些 example，欢迎来玩。</figcaption>
</figure>

当然，我们自己的论文也是如此（肯定可以做到完美的复现，我自己在内部也复现过三次），不过可能需要 16 个 node、128 张 GPU。122B 需要的资源可能再多一些，28 × 8 张 GPU 的开销还是非常昂贵的。对于算力不足的 team，可以先在我们小的 toy example 玩一下。如果算力充足，非常欢迎大家来复现。有任何问题，我都会第一时间 support。

希望大家多多支持 多多star 有任何issue我们都会及时回复～
