---
hide:
  - navigation
  - toc
---

# Yichuan Wang 

## Bio ![profile](https://github.com/yichuan-w/yichuan-w.github.io/assets/73766326/9129f24b-aa5e-4674-a918-4b2160887792){align=right style="width:7.5em; margin-left: 0.5em; margin-top: 0.5em; border-radius: 1em;"}

I am a PhD candidate fortunate to be advised by **[Joseph E. Gonzalez](https://people.eecs.berkeley.edu/~jegonzal/)** and **[Matei Zaharia](https://people.eecs.berkeley.edu/~matei/)** at **UC Berkeley** in **[SkyLab](https://sky.cs.berkeley.edu/)** and **[BAIR](https://bair.berkeley.edu/)**. I also collaborate closely with **[Sewon Min](https://www.sewonmin.com/)** and **[Ion Stoica](https://people.eecs.berkeley.edu/~istoica/)**. I received my B.E. in Computer Science and Technology from the **ACM Honored Class** at Shanghai Jiao Tong University (**SJTU**). My research focuses on **machine learning systems**, particularly agent infrastructure, especially search infrastructure, LLM serving, and LLM post-training. Recently, I have been working on **agentic RL**, e.g., [ArtRL](https://arxiv.org/pdf/2612.21970), where coding agents rewrite training tasks online so that every task adapts its difficulty to the policy's current ability. My research has received **[best-paper awards at MLSys](https://mlsys.org/media/mlsys-2026/best-papers/Best-Research-Paper-LEANN.pdf)**. If you share similar research interests, I'd love to connect and chat!

During my undergraduate studies, I collaborated with **Prof. [Jinyang Li](http://www.news.cs.nyu.edu/~jinyang/)** at NYU and **Dr. [Minjie Wang](https://jermainewang.github.io/)** on projects related to scaling up GNN training. At SJTU, I was supervised by **Prof. [Quan Chen](https://www.cs.sjtu.edu.cn/~chen-quan/)** at SJTU. 

I enjoy connecting with researchers and practitioners in the field. Feel free to reach out via email or DM me on [Twitter](https://twitter.com/YichuanM). For more details about my background, you can view my [CV](asset/CV/YichuanCV.pdf) and [Statement of Purpose](https://docdro.id/OvdjJ6Q) from my graduate school applications.

In my spare time, I contribute to open-source projects like [SGLang](https://github.com/sgl-project/sglang) and [torchtitan](https://github.com/pytorch/torchtitan).
More recently, I have dedicated significant time to maintaining [LEANN](https://github.com/StarTrail-org/LEANN) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/LEANN?style=social), a system that manages every piece of your context on device and enables seamless interaction with LLMs. It has evolved from a research prototype into an open-source community project with 80 active contributors.
I also maintain [PixelRAG](https://github.com/StarTrail-org/PixelRAG) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/PixelRAG?style=social), a multimodal RAG system that retrieves directly over web *screenshots* instead of extracted text — keeping the layout, tables, and figures that text-only pipelines throw away. You can try it in the [live playground](https://pixelrag.ai/).
Many of our research projects on agent memory systems and personal agent systems are gathered under [StarTrail](https://startrail-org.github.io/), where you can find more.

*:fontawesome-solid-inbox: Work Email: [yichuan_wang@berkeley.edu](mailto:yichuan_wang@berkeley.edu)*

*:fontawesome-solid-inbox: Personal Email: [yichuanmistygrass@gmail.com](mailto:yichuanmistygrass@gmail.com)*

<span style="font-size:2em;">
  [:fontawesome-solid-envelope:](mailto:yichuanmistygrass@gmail.com)
  [:academicons-google-scholar:](https://scholar.google.com/citations?user=N96BY7AAAAAJ&hl=en)
  [:fontawesome-brands-github:](https://github.com/yichuan-w)
  [:fontawesome-brands-linkedin:](https://www.linkedin.com/in/yichuan-wang-7518b4225/)
  [:fontawesome-brands-twitter:](https://twitter.com/YichuanM)
  [:fontawesome-brands-weixin:](#bio "WeChat: yichuanwang0324")
  [:academicons-cv:](asset/CV/YichuanCV.pdf) <!-- Your CV link -->
</span>

## News
[12/2026] Excited to release [ArtRL](https://artrl.ai) ![GitHub Repo stars](https://img.shields.io/github/stars/facebookresearch/ArtRL?style=social): agentic RL where every task adapts to the policy, online. Instead of training on a fixed task set, ArtRL rewrites tasks as the policy improves, giving 1.7–2× the gain of fixed-task RL, better generalization to OOD agentic benchmarks, and far less reward hacking. It plugs into any RL loop in 4 lines. Check out the [paper](https://arxiv.org/abs/2612.21970) and the [code](https://github.com/facebookresearch/ArtRL)! Read the walkthrough in [English](blog/artrl.md) or [中文](blog/artrl-zh.md).

[11/2026] Released [StreamEmbed](https://github.com/StarTrail-org/StreamEmbed): search your screen history by describing what you saw. It indexes a screenshot every 5 s right on your laptop, 2.8–3.7× faster than Qwen3-VL-Embedding-2B. Check out the [paper](https://arxiv.org/abs/2611.18516), the [thread](https://x.com/YichuanM/status/2123166130877661551), and install it from [PyPI](https://pypi.org/project/streamembed/).

[11/2026] Released a blog post on RL algorithms: [Beyond Score Centering: What Else Can We Optimize in Async RL?](https://sky-posttrain.github.io/score-centering-async-rl/) ([code](https://github.com/yichuan-w/Async-RL-Science)). It is our first study of how RL algorithms behave under async training: what to add on top of score centering (a state-level KL mask and an age-scheduled KL penalty), and why sampling the rollout buffer at random beats oldest-first. The code, the runs and the plotting scripts behind every figure are open source.

[11/2026] Two new preprints on vision-language agents! [GeoGuesser Bench](https://arxiv.org/abs/2611.02698) benchmarks VLM agents on interactive geolocation, and [DR Pixel](https://arxiv.org/abs/2611.03097) ([code](https://github.com/StarTrail-org/DRPixel)) does page-native deep research with vision-language models.

[10/2026] Gave a talk on [Agentic RL Training in PyTorch](https://events.linuxfoundation.org/pytorch-conference-north-america/program/schedule/?id=1256335) at PyTorch Conference 2026 in San Jose ([video](https://www.youtube.com/watch?v=dOTxc4-EqmE)).

[10/2026] Passed my qualifying exam and became a PhD candidate!

[08/2026] We wrote a [blog post](/blog/GDN-train-inference-mismatch-asyncRL) on killing the training-inference numeric mismatch in RL for linear attention, and on whether it actually helps async RL. There is also a [thread](https://x.com/YichuanM/status/2085463113189802207) on it.

[06/2026] Excited to release [PixelRAG](https://github.com/StarTrail-org/PixelRAG) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/PixelRAG?style=social), a next-generation search assistant for LLMs: it retrieves directly over web *screenshots* instead of extracted text, keeping the layout, tables and figures that text-only pipelines throw away. Read the [paper](https://arxiv.org/abs/2606.28344), or try it in the [live playground](https://pixelrag.ai/)!

[05/25/2026] I joined the Meta MSL Infra PyTorch team as a Research Scientist Intern, working on post-training infrastructure.

[05/20/2026] LEANN received the **MLSys 2026 Best Paper Award**!

[01/26/2026] LEANN is accepted in MLSys, see you in Bellevue!

[12/12/2025] Happy to release [DS SERVE](https://berkeley-large-rag.github.io/RAG-DS-Serve/), a framework for efficient and scalable neural retrieval and the largest open vector store over pre-trained data. Check out our [live demo](http://api.ds-serve.org:30888/ui)!

[09/22/2025] DLPM is verified to work on real workload at [Yandex LLM serving stack](https://github.com/tazjin/sglang/pull/1)!

[08/10/2025] We release [LEANN](https://github.com/StarTrail-org/LEANN) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/LEANN?style=social), a fully local RAG with 97% storage savings. One of the first open-source engines to bring semantic search to Claude Code, all with zero cloud cost and full privacy. Drop me an email if you’d like to contribute — we’re on a mission to build an engine that understands every piece of data on your PC.

[06/20/2025] I will attend SIGMOD in Berlin this year. Let's chat about vector database, RAG, LLM and we can hang around!

[01/01/2025] Happy to share my first work at Berkeley, [DLPM](https://arxiv.org/abs/2501.14312) — an efficient, fair, and load-balanced LLM serving engine. Thanks to all collaborators from LMSys!

[08/29/2024] After being rejected once, DiskGNN has finally been accepted by SIGMOD25. See you in Berlin! ​:smile:


[08/13/2024] Starting my PhD journey at SkyLab—excited. :party_popper:

[05/08/2024] We put DiskGNN on [Arxiv](https://arxiv.org/pdf/2405.05231) If you want to train a super-large-scale GNN while balancing speed and accuracy, you should try it! We will integrate it into DGL asap. :fire:

## Education

### UC Berkeley ![Image title](images/UCB-Logo.webp){ align=right style="height:6em; border-radius: 0.5em;"}

*Starting from Sept. 2024*

**PhD Candidate in EECS**


### Shanghai Jiao Tong University![Image title](images/favicon.png){ align=right style="height:6em; border-radius: 0.5em;"}

*Sept. 2020 -- June 2024*

***B.Eng. in Computer Science at ACM Honors Class**, advised by Prof. [Quan Chen](https://www.cs.sjtu.edu.cn/~chen-quan/), Prof. [Yong Yu](https://scholar.google.com/citations?user=-84M1m0AAAAJ)*


### New York University Courant Institute![Image title](images/nyu.png){ align=right style="height:6em; border-radius: 0.5em;"}

*July. 2023 -- Dec. 2023*

***Research assistant**, advised by Prof. [Jinyang Li](http://www.news.cs.nyu.edu/~jinyang/)*

## Publications

Full list on [Google Scholar](https://scholar.google.com/citations?user=N96BY7AAAAAJ&hl=en).

### Selected Publications

*First, co-first, and second-author papers.*

1.**ArtRL: Adaptively Rewriting Tasks Online for Agentic RL** [pdf](https://arxiv.org/pdf/2612.21970) [website](https://artrl.ai) [repo](https://github.com/facebookresearch/ArtRL) ![GitHub Repo stars](https://img.shields.io/github/stars/facebookresearch/ArtRL?style=social)

**Yichuan Wang\***, Zhifei Li\*, Fangzhou Zhao\*, Jiacheng Zhu, Shuhua Yu, Tianyu Liu, Davide Italiano, Ravi Netravali, Tri Dao, Alex Dimakis, Ion Stoica, Matei Zaharia, Joseph E. Gonzalez

\*indicates equal contribution

**Preprint**

2.**LEANN: A Low-Storage Vector Index** [pdf](asset/leann_paper.pdf) [poster](asset/leann_poster.pdf) [repo](https://github.com/StarTrail-org/LEANN) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/LEANN?style=social)

**Yichuan Wang**, Zhifei Li, Shu Liu, Yongji Wu, Ziming Mao, Yilong Zhao, Xiao Yan, Zhiying Xu, Yang Zhou, Ion Stoica, Sewon Min, Matei Zaharia, Joseph E. Gonzalez

**[MLSys 2026, Best Paper Award](https://mlsys.org/media/mlsys-2026/best-papers/Best-Research-Paper-LEANN.pdf)** (Short version in [VecDB@ICML2025](https://openreview.net/pdf?id=iVYBpQWGhq))

3.**PIXELRAG: Web Screenshots Beat Text for Retrieval-Augmented Generation** [pdf](https://arxiv.org/pdf/2606.28344) [repo](https://github.com/StarTrail-org/PixelRAG) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/PixelRAG?style=social) [playground](https://pixelrag.ai/)

**Yichuan Wang\***, Zhifei Li\*, Zirui Wang, Paul Teiletche, Lesheng Jin, Matei Zaharia<sup>†</sup>, Joseph E. Gonzalez<sup>†</sup>, Sewon Min<sup>†</sup>

\*indicates equal contribution, <sup>†</sup>indicates equal advising

**Preprint** (Short version accepted by [EMM-QA@ICML2026](https://qanta-org.github.io/competition/2026/icml/): Efficient Multimodal Question Answering)

4.**GeoGuesser Bench: Benchmarking Vision-Language Agents on Interactive Geolocation** [pdf](https://arxiv.org/pdf/2611.02698)

Huanzhi Mao\*, **Yichuan Wang\***, Michael Koo, Wenyuan Huang, Huy Doan, Jinghan Xia, Ziyao Wang, Joseph E. Gonzalez

\*indicates equal contribution

**Preprint**

5.**DR Pixel: Page-Native Deep Research with Vision-Language Models** [pdf](https://arxiv.org/pdf/2611.03097) [repo](https://github.com/StarTrail-org/DRPixel) ![GitHub Repo stars](https://img.shields.io/github/stars/StarTrail-org/DRPixel?style=social) [data](https://huggingface.co/datasets/HughieHu/drpixel-bench)

Tiansheng Hu, **Yichuan Wang**, James V. Talwar, Nicholas Tomlin, Chen Zhao, Sewon Min

**Accepted by ICLR 2027**

6.**StreamEmbed: Real-Time Indexing from Pixels for Screenshot Retrieval** [pdf](https://arxiv.org/abs/2611.18516) [repo](https://github.com/StarTrail-org/StreamEmbed) [pypi](https://pypi.org/project/streamembed/) [data](https://huggingface.co/datasets/dayoon/ScreenMemEval)

Dayoon Ko, **Yichuan Wang**, Soyeong Jeong, Joseph E. Gonzalez, Gunhee Kim, Sewon Min

**Preprint**

7.**DS SERVE: A Framework for Efficient and Scalable Neural Retrieval** [pdf](https://berkeley-large-rag.github.io/RAG-DS-Serve/assets/DS_SERVE_Camera_Ready.pdf) [website](https://berkeley-large-rag.github.io/RAG-DS-Serve/) [poster](asset/AAAI_Poster_Draft.pdf) [repo](https://github.com/Berkeley-Large-RAG/RAG-DS-Serve) ![GitHub Repo stars](https://img.shields.io/github/stars/Berkeley-Large-RAG/RAG-DS-Serve?style=social)

Jinjian Liu\*, **Yichuan Wang\***, Xinxi Lyu, Rulin Shao, Joseph E. Gonzalez, Matei Zaharia, Sewon Min

\*indicates equal contribution

**Accepted by AAAI 2026 Demo**

8.**Locality-aware Fair Scheduling in LLM Serving** [pdf](https://arxiv.org/pdf/2501.14312) [poster](asset/DLPM(poster).pdf)

Shiyi Cao\*, **Yichuan Wang\***, Ziming Mao, Pin-Lun Hsu, Liangsheng Yin, Tian Xia, Dacheng Li, Shu Liu, Yineng Zhang, Yang Zhou, Ying Sheng,  Joseph E. Gonzalez, Ion Stoica

\*indicates equal contribution

**Preprint**

9.**DiskGNN: Bridging I/O Efficiency and Model Accuracy for Out-of-Core GNN Training** [pdf](asset/diskgnn_paper.pdf) [poster](asset/DiskGNN_poster_yichuan.pdf) [slides](asset/SIGMOD%20Research%202_DiskGNN.pdf)

Renjie Liu\*, **Yichuan Wang\***, Xiao Yan, Zhenkun Cai, Minjie Wang, Haitian Jiang, Bo Tang, Jinyang Li

\*indicates equal contribution

**Accepted by SIGMOD 2025(Oral)**

### Other Publications

1.**TitanRL: Unified Models for Large-Scale Agentic Reinforcement Learning** [repo](https://github.com/pytorch/torchtitan/tree/main/torchtitan/rl)

Felipe Mello\*, Jiani Wang\*, Peng Zhang, **Yichuan Wang**, Angel Li, Tushar Jain, Andrew Or, Pian Pawakapan, Jessica Zhong, Shuhua Yu, Chen Zhang, Driss Guessous, Zhuohan Li, Tianyu Liu

\*indicates equal contribution

**Under Review at MLSys 2027**

2.**EasyPPO: Stabilizing the Critic Is Key** [pdf](https://arxiv.org/abs/2609.36802)

Xuanyi Zhou, Qiuyang Mang, Huanzhi Mao, Dacheng Li, Wenhao Chai, Mayank Mishra, **Yichuan Wang**, Karthik Narasimhan, Alvin Cheung, Joseph E. Gonzalez

**Preprint**

3.**OARS: On Post-Training for Cost-Efficient Heterogeneous Multi-Agent Systems** [pdf](https://drive.google.com/file/d/1wlYecy_dbmyFPkUrH7NoL9MtbyFcKkgE/view)

Shang Yang, Zhichen Zeng, Shi Dong, **Yichuan Wang**, Siqi Chen, Junxian Guo, Joseph E. Gonzalez, Banghua Zhu, Song Han

**Accepted by ICLR 2027**

4.**Token Latency Fairness: Performance Isolation for Multi-Tenant LLM Serving** [pdf](https://arxiv.org/abs/2609.18112)

Dev Bali, Soujanya Ponnapalli, **Yichuan Wang**, Natacha Crooks, Scott Shenker, Matei Zaharia

**Preprint**

5.**Premix: Towards Optimal Caching for Hybrid LLM Serving** [pdf](https://arxiv.org/abs/2612.17776)

Yi Pan, Yibo Wu, Kan Zhu, Ziming Mao, Shu Liu, Hanfei Yu, Yiyu Liu, William X. Zheng, Ziyun Chen, Xingyang Li, Hongtao Zhang, **Yichuan Wang**, Yibo Peng, Kunjun Li, Baris Kasikci, Ion Stoica

**Preprint**

6.**What Does Better Retrieval Buy Coding Agents? A Cross-Level Study of Retrieval, Context Acquisition, and Issue Resolution** [workshop](https://realm-workshop.github.io/accepted_papers/)

Jingzhuo Hu, Aakash Suresh, Zhifei Li, Hanchen Li, **Yichuan Wang**

**EMNLP 2026 Workshop REALM**

Served in an advisor role

7.**FrontierSmith: Synthesizing Open-Ended Coding Problems at Scale** [pdf](https://arxiv.org/abs/2605.14445) [repo](https://github.com/FrontierCS/FrontierSmith)

FrontierCS Team

**Accepted by NeurIPS 2026 (Spotlight)**

8.**Autellix: An Efficient Serving Engine for LLM Agents as General Programs** [pdf](https://arxiv.org/abs/2502.13965)

Michael Luo, Xiaoxiang Shi, Colin Cai, Tianjun Zhang, Justin Wong, **Yichuan Wang**, Chi Wang, Yanping Huang, Zhifeng Chen, Joseph E. Gonzalez, Ion Stoica

**Accepted by NSDI 2026**

9.**The Danger of Overthinking: Examining the Reasoning-Action Dilemma in Agentic Tasks** [pdf](https://www.arxiv.org/abs/2502.08235)

Alejandro Cuadron, Dacheng Li, Wenjie Ma, Xingyao Wang, **Yichuan Wang**, Siyuan Zhuang, Shu Liu, Luis Gaspar Schroeder, Tian Xia, Huanzhi Mao, Nicholas Thumiger, Aditya Desai, Ion Stoica, Ana Klimovic, Graham Neubig, Joseph E. Gonzalez

**Preprint**

10.**Forming Scalable, Convergent GNN Layers that Minimize a Sampling-Based Energy** [pdf](https://arxiv.org/abs/2310.12457)

Haitian Jiang, Renjie Liu, Zengfeng Huang, **Yichuan Wang**, Xiao Yan, Zhenkun Cai, Minjie Wang, David Wipf

**Accepted by ICLR 2025**

11.**Optimizing Dynamic Neural Networks with Brainstorm**  [pdf](https://www.usenix.org/system/files/osdi23-cui.pdf)

Weihao Cui, Zhenhua Han, Lingji Ouyang, **Yichuan Wang**, Ningxin Zheng, Lingxiao Ma, Yuqing Yang, Fan Yang, Jilong Xue, Lili Qiu, Lidong Zhou, Quan Chen, Haisheng Tan, Minyi Guo. 

**Accepted by OSDI 2023**

12.**Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research** [pdf](https://arxiv.org/abs/2612.03329)

Bohan Lyu, Hengyu Fu, Zhifei Li, et al. (75 authors, including **Yichuan Wang**)

**Preprint**

13.**Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?** [pdf](https://mini-frontier-lab.ai/paper/) [website](https://mini-frontier-lab.ai/) [repo](https://github.com/facebookresearch/Mini-Frontier-Lab)

Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, **Yichuan Wang**, Zhifei Li, et al. (25 authors)

**Preprint**

14.**FrontierCS 2: A Benchmark for Computer Science R&D** [pdf](https://arxiv.org/abs/2610.29932) [website](https://frontier-cs.org) [repo](https://github.com/FrontierCS/FrontierCS-2)

FrontierCS Team

**Preprint**

15.**StreamEval: Evaluating Interactive Streaming Video Generation Models** [pdf](https://arxiv.org/abs/2610.28402) [leaderboard](https://streameval.ai)

StreamEval Team

**Preprint**

16.**FrontierCS: Evolving Challenges for Evolving Intelligence** [pdf](https://arxiv.org/abs/2512.15699) [repo](https://github.com/FrontierCS/Frontier-CS) ![GitHub Repo stars](https://img.shields.io/github/stars/FrontierCS/Frontier-CS?style=social)

FrontierCS Team

**Accepted by ICML 2026**

## Selected Blog Posts
- [ArtRL: Toward Agentic RL That Can Run Forever Without Running Out of Tasks](blog/artrl.md) · [中文版](blog/artrl-zh.md) · December 2026. What can a coding task still teach a model that solves it 12 times out of 12?
- [Zero-KL RL: Defending Against the Training-Inference Numeric Mismatch in RL (Especially Linear Attention) — and Whether It Helps Async RL](/blog/GDN-train-inference-mismatch-asyncRL) - Aug 2026. Driving the trainer/generator logprob gap to exactly zero for linear attention, and measuring what it buys under async RL. **130k+ views** ([thread](https://x.com/YichuanM/status/2085463113189802207), [code](https://github.com/yichuan-w/torchtitan-batch-invarient-GDN)); presented in an invited talk at MiniMax.
- [Beyond Score Centering: What Else Can We Optimize in Async RL?](https://sky-posttrain.github.io/score-centering-async-rl/) - Nov 2026. Our first study of how RL algorithms behave under async training ([thread](https://x.com/YichuanM/status/2122407135162282346), [code](https://github.com/yichuan-w/Async-RL-Science)); presented in an invited talk at MiniMax.

## Invited Talks
- [11/2026] **MiniMax** - Async RL and the Training-Inference Mismatch, based on my blog posts [Beyond Score Centering: What Else Can We Optimize in Async RL?](https://sky-posttrain.github.io/score-centering-async-rl/) and [Defending Against the Training-Inference Numeric Mismatch in RL](/blog/GDN-train-inference-mismatch-asyncRL)
- [10/2026] **PyTorch Conference 2026** - [Agentic RL Training in PyTorch](https://events.linuxfoundation.org/pytorch-conference-north-america/program/schedule/?id=1256335) [[Video]](https://www.youtube.com/watch?v=dOTxc4-EqmE)
- [10/2026] **EPIC Lab Retreat** (David Brower Center) - Why Images Dominate Text for Retrieval ([PixelRAG](https://github.com/StarTrail-org/PixelRAG)); talk + poster
- [05/2026] **MLSys 2026, Best Paper Session** - [LEANN: A Low-Storage Vector Index](https://mlsys.org/virtual/2026/oral/3786) [[Slides]](https://mlsys.org/media/mlsys-2026/Slides/3786_vlIWXsd.pdf)
- [05/2026] **Sky Retreat** - [PixelRAG: Retrieval and Reading in Pixel Space over Millions of Web Screenshots](https://github.com/StarTrail-org/PixelRAG) [[Video]](https://www.youtube.com/watch?v=TU_BRALzrDg)
- [01/2026] **Sky Winter Retreat** - [LEANN: Towards Lightweight Vector Search and RAG Everything on PC](https://github.com/StarTrail-org/LEANN) [[Video]](https://www.youtube.com/watch?v=920S693B6L8)
- [10/2025] **Lightspeed interview** - LEANN: Towards Lightweight Vector Search and RAG Everything on PC
- [09/2025] **Bytedance Data Team** - [LEANN: Towards Lightweight Vector Search and RAG Everything on PC](https://docs.google.com/presentation/d/1JTiob6NWVzC_irqY0W9_fpnnYS-Ns6msh_O2IIXmOD8/edit?slide=id.g37d4d20d110_0_22#slide=id.g37d4d20d110_0_22)
- [07/2025] **SIGMOD 2025** - [DiskGNN: Bridging I/O Efficiency and Model Accuracy for Out-of-Core GNN Training](https://docs.google.com/presentation/d/1QBVBRG2H1SIQPHLdntPPqw8rfbBgbNgnkqxfUW4kGSQ/edit?slide=id.g3aed71a66f8_2_75#slide=id.g3aed71a66f8_2_75)
- [01/2025] **LMsys** - [SGLang-FLPM](https://docs.google.com/presentation/d/1VYXJoLwn1V1zxNnZol_bbAbPD4YAHcjZOUd0_UdrXko/edit?slide=id.g32e771aa8e9_0_0#slide=id.g32e771aa8e9_0_0) [[Video]](https://www.youtube.com/watch?v=KwCrPPiRwso)

## Tutorials
- [From REINFORCE to Score Centering](asset/talks/rl-reinforce-to-score-centering.html) [[PPTX]](asset/talks/rl-reinforce-to-score-centering.pptx) - A 30-minute walk through policy gradient: REINFORCE → Actor-Critic → TRPO → PPO → GRPO → train-inference mismatch → score centering.
- [Dissecting the Training-Inference Mismatch in RL](https://docs.google.com/presentation/d/1N5llh1tzHnqsUPk68GAkr1bAk56F9P6XM-tdhEQKoig/edit?slide=id.p#slide=id.p) - A layer-by-layer breakdown of where trainer/generator logprob gaps come from: floating point → kernels → inference engine → RL algorithm.
- [Training Long-Horizon Agents the PyTorch-Native Way](https://docs.google.com/presentation/d/1_piCF9R9qRiJJiTaWOZmYTSrrVePJQLsVuYauwLbrRk/edit?slide=id.h4fd9cd576a5494a9_3_16#slide=id.h4fd9cd576a5494a9_3_16) - How to train long-horizon agents with RL using a PyTorch-native stack.

## Mentorship
- [Zhifei Li](https://zhifei.li/) → Princeton CS PhD
- Jinjian Liu → UIUC MSCS

## Services
- [2026] ICLR 2027 Conference Reviewer
- [2026] NeurIPS 2026 Conference Reviewer
- [2026] ICML 2026 Conference Reviewer
- [2026] ICML 2026 Workshop EMM-QA Reviewer
- [2026] ACM CAIS 2026 Workshop AID-Wild Reviewer
- [04/2025] SIGMOD'25 Artifact Evaluation Committee
- [03/2025] MLsys'25 Artifact Evaluation Committee
- [02/2025] Eurosys'25 Artifact Evaluation Committee
- [07/2024] SIGCOMM'24 Artifact Evaluation Committee
- [04/2024] OSDI'24  Artifact Evaluation Committee 
- [04/2024] USENIX ATC'24  Artifact Evaluation Committee 	

## Misc/Hobbies

I like playing basketball! (But unfortunately, it seems that there aren't any good basketball courts near Berkeley.) So now, I might (or rather, I can only) play more badminton(I still enjoy). Besides that, I've been an NBA fan for 15 years, and I like Chris Paul! In recent years, I've also become very interested in the Premier League(I love Manchester City, come on Blue Moon!). If you share the same interests, we should chat/hang out!

## Blog Posts

Here are my thoughts and comments on various research papers and topics in systems and ML, along with practical lessons learned from my development experience:

### Research Vision
- [Rethinking the Search Stack for the AI Era](/blog/build-search-engine-for-AI) - Why we need to move beyond traditional search APIs for LLM agents and build native retrieval stacks.

### Production & Entrepreneurship Thoughts
- [Rethinking RL as a Service and the Position of RL Infrastructure](/blog/rethinking-rl-as-a-service) - Why RL infrastructure is a compelling systems direction, but RL as a generic enterprise service is still a difficult business in May 2026.

### Tech Development Experience

- [Bag of Tricks in Open Source RL Infra](/blog/bag-of-tricks-in-open-source-rl-infra/) - To be finished. Rollout concurrency, GPU utilization, and load balancing across DP ranks.
- [Mastering DiskANN: Practical Lessons from Building Large-Scale Vector Search Systems](/blog/How-to-build-diskANN-perfectly) - Practical recipes for configuring DiskANN, from optimal compression rates to avoiding hidden metric pitfalls, based on experience building LEANN and DS-serve.
- [Lessons Learned in Development - LEANN Project](/blog/lessons_learned_in_dev_leann) - Practical insights from building RAG systems, including chunk overlap strategies, data format optimization, and embedding model comparisons
- [Defending Against the Training-Inference Numeric Mismatch in RL (Especially Linear Attention)](/blog/GDN-train-inference-mismatch-asyncRL) - Aug 2026. Driving the trainer/generator logprob gap to exactly zero for a Gated DeltaNet model on TorchTitan RL + vLLM, and measuring what that is actually worth under async off-policy RL.

<details markdown="1">
<summary><strong>Misc</strong></summary>

- [Opportunities in the Open-Source Agentic RL Landscape](/blog/summer-plan) - The missing end-to-end open-source pipeline: domain-specialized RL plus on-policy distillation, and where the highest-impact contributions are.

</details>

<details markdown="1">
<summary><strong>Paper Reads</strong></summary>

- [My Thoughts on ReasonIR paper](/blog/reasonir) - My thoughts on ReasonIR paper, reasoning-based information retrieval
- [My Thoughts on Qwen3 Embedding paper](/blog/qwen3embedding) - My thoughts on Qwen3 Embedding paper, advancing text embedding through foundation models
- [My Thoughts on RAGCache paper](/blog/ragcache) - My thoughts on RAGCache paper [arxiv](https://arxiv.org/abs/2404.12457)
- [My Thoughts on Exploring Orak: A Unified Benchmark for LLM Agents in Games paper](/blog/game_eval) - My thoughts on Orak paper, a comprehensive evaluation on Game Plantform [arxiv](https://arxiv.org/abs/2506.03610)

</details>

*[See all blog posts →](/blog)*
