# What 230 arXiv Source Archives Leak: Reading the Comments Behind a Month of Hugging Face Daily Papers

*December 2026. An experiment run end to end by an AI coding agent (Claude Code): I gave the instruction; the agent fetched the sources, scanned them, read the flagged papers, and drafted this post. Every item quotes the source file and line so it can be checked.*

When you upload a paper to arXiv, you usually upload the LaTeX source, and arXiv hands that source to anyone who asks for it. That includes every `%` comment, every table row you commented out, and every note your coauthors left for each other. I wanted to know what the most-upvoted papers of the past month leave behind in there, and in particular whether the source ever shows numbers or conclusions being changed.

**The short version.** Out of 230 papers, I found no case where the source shows a number being invented. I found one paper where a competitive row was removed from the results tables, one published table with numbers that do not add up, one internal note that contradicts the published data description, and a handful of papers whose conclusions were drafted before the experiments existed. Most of the rest was harmless, and a few papers were models of good bookkeeping.

!!! warning "How to read this post"
    A comment in a source file shows that something *changed*. It does not show *why*. A removed row may be a failed baseline or a bug the authors caught. I quote the source with file and line so you can check each item yourself, and I grade the evidence. I am not accusing anyone of misconduct, and you should not read any item below as that. Names that appear in source comments are replaced with roles.

## What I did

- **Sample.** For each day from 2026-11-18 to 2026-12-18 with a [Hugging Face Daily Papers](https://huggingface.co/papers) list (23 weekdays), take the ten most-upvoted papers. After removing repeats: 230 papers.
- **Download.** Fetch each paper's source from `arxiv.org/e-print/<id>`. All 230 had LaTeX source; 2.6 GB in total.
- **Coarse pass (scripted).** For every `.tex` file, extract comments and dead blocks (`\iffalse`, `comment` environments, text after `\end{document}`), then flag:
    - comments with doubt or revision wording (placeholder, TBD, rerun, by hand, dropped, excluded, and so on), in English and Chinese;
    - commented-out table rows whose numbers differ from the live row with the same label;
    - commented-out sentences and macros that sit next to a live version with different numbers;
    - in the *live* tables: "Avg" columns that do not equal the mean of their row, and identical `mean ± std` pairs in different rows.
- **Fine pass (reading).** Open every flagged paper and read the flagged region against the text that actually compiles.

Some numbers on the raw material:

| | |
|---|---|
| Papers | 230 |
| Papers with no comments at all in their `.tex` files | 91 |
| Comment lines across the other 139 | about 14,200 |
| Papers with a substantial amount of commented-out prose or results | about 26 |
| Commented-out table rows containing numbers | 297 |

So roughly two in five top papers ship a clean source, and most of the interesting material sits in about two dozen papers.

## Tier A: the source shows a result or claim being changed

### A1. A competitive row removed from the results tables

[Stable Gated DeltaNet-2](https://arxiv.org/abs/2611.34051) (2611.34051; #1 on Nov 27, 143 upvotes).

The main results table (`table/short_task.tex`) has a row for a method called FG-GDN that is commented out in both the recurrent and the hybrid setting. In the hybrid setting the removed row held the best perplexity in all four columns:

```latex
% table/short_task.tex:102-108
% \quad FG-GDN
% & 49.93
% & 71.49 & 52.00 & 53.91
% & 30.12 & 56.06 & 34.40
% & 41.30 & 55.20 & 54.92
% & \textbf{7.532} & \textbf{7.503} & \textbf{7.494} & \textbf{7.493}
% & \underline{8.219} \\
```

The live "Ours" row in the same block reads 7.594 / 7.564 / 7.557 / 7.558 on those columns. On average accuracy "Ours" is ahead (50.53 against 49.93), so the removal does not change the headline.

A second table, `table/ruler_small.tex`, is not included in the paper at all. In its hybrid block the same removed method beats "Ours" on the overall average:

| Hybrid setting, RULER subset | Avg | 32K | 128K |
|---|---|---|---|
| FG-GDN (commented out, lines 115-123) | 34.23 | 59.45 | 13.80 |
| Ours (line 157 onward) | 33.57 | 59.05 | 11.75 |

The published RULER table (`table/ruler_full.tex`) carries this commented-out caption text:

```latex
% table/ruler_full.tex:19-22
% For this provisional compilation, \texttt{ortho} and \texttt{fg2} are mapped
% to Ours and FG-GDN, and L/LF to Recurrent/Hybrid.
% Combined averages are computed from displayed task scores and remain
% provisional pending verification of checkpoint and evaluation-protocol alignment.
```

"FG-GDN" does not appear anywhere in the compiled text. **What this shows:** a method that was evaluated alongside the others, and that was better than the proposed method on some metrics, was taken out before release. **What it does not show:** why. The internal name `fg2` suggests it may be the authors' own earlier variant, not an external baseline, and the "pending verification" note suggests they may not have trusted its numbers.

### A2. A claim written before the result, then withdrawn

[Revisiting LLMs as Context Engineers](https://arxiv.org/abs/2611.30494) (2611.30494; #9 on Nov 27).

This source still contains the full advisor-student review thread. The exchange in the introduction is the clearest example in the whole sample of a claim running ahead of the evidence, and of an advisor stopping it:

```latex
% sec/intro.tex:70-71
% Specifically, on MiddleMatch, we show that combining (1) and (2) consistently improves TF-GRPO's performance.
% [advisor]: I remember I said that if you don't have the results, do not claim this.
%   Where is your results of combining 1 and 2??? If I am the reviewer, I will recommend
%   desk rejection on this.
% [student]: will be added after providing the positive results
% [student]: Running RAG k=1/3/5/10 now
```

The claim is not in the published text, so the process worked. Two smaller traces from the same thread are worth knowing about when you read the paper:

- **Seeds.** The published appendix says "Each method is run with 5 random seeds ({0, 1, 2, 3, 4})" (`sec/app.tex:72`). The commented thread says something different about what those seeds do:

    ```latex
    % sec/benchmark.tex:216-217
    % [advisor]: What is the LLM you used? Running on what kind of GPUs? Do you fix seed? ...
    % [student]: done, seed is meaningless?(T>0 and vllm using tp-parallel), I set seed but
    %   actually it doesn't work. for GPUs, I use 5 different GPUs, so I omit it
    ```

    The five runs are real repeats, and the reported standard deviations are still meaningful. But by the author's own note the seed values do not make a run reproducible.

- **A baseline that never got numbers.** An older version of the main table has the row `TextGrad & TBD & TBD & TBD & TBD & TBD & TBD & TBD & TBD` (`sec/benchmark.tex:515`). TextGrad is still described in the setup section of the published paper.

To the authors' credit, this is a paper whose main finding is that the methods mostly do *not* work, and the thread shows the advisor repeatedly pushing for weaker, better-supported wording.

### A3. A baseline row changed from all-100 to measured values

[Self-Evolving Evaluation Environments for Computer-Use Agents](https://arxiv.org/abs/2611.30962) (2611.30962; #6 on Nov 25).

An older copy of the per-round results table is commented out below the live one. Rounds R1 to R4 are identical in both. Only the first agent's round-0 row differs:

```latex
% main.tex:425 (commented out)
% & R0 & 100.0 & 100.0 & 100.0 & 100.0 & 100.0 & 100.0 & 100.0 & 100.0 & 100.0 & 11.5 \\

% main.tex:340 (live)
& R0 & 90.0 & 92.9 & 77.8 & 94.1 & 84.6 & 100.0 & 75.0 & 100.0 & 89.0 & ...
```

The change lowers the starting score from 100.0 to 89.0, which makes the paper's "tasks get harder each round" curve *less* steep. My reading is that the first version reported the seed tasks as solved by construction and the final version reports a real run. That is a correction in the honest direction, but it is a case of a headline row being replaced.

### A4. Dataset statistics that changed between versions

[StreamJIT](https://arxiv.org/abs/2612.15490) (2612.15490; #7 on Dec 14). The old dataset table is commented out under the new one in `sec/4_data.tex`:

| | Old (lines 121-125) | Live (lines 68-72) |
|---|---|---|
| Videos (train / test) | 436 / 71 | 436 / 71 |
| Test duration (h) | 0.98 | 1.08 |
| Labeled windows (total) | 13,162 | 41,751 |
| Confirmed events (total) | 1,170 | 1,187 |

The event total is an arithmetic fix (999 + 188 = 1,187). The tripling of labeled windows over the same 507 videos is probably a change in window stride, but the paper does not say.

## Tier B: published numbers that do not add up

These come from the checks on the live tables, not from comments.

### B1. Two different methods with the same mean and standard deviation

[Quantization Everywhere with Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568) (2612.00568; #7 on Dec 9), Table `tab:llama3-1b` in `sections/experiment.tex`:

| Line | Bits | Method | Best of 5 | Mean ± Std |
|---|---|---|---|---|
| 85 | 3/16 | DSQ | 57.42 | **52.14 ± 10.71** |
| 90 | 2/16 | ParetoQ | 57.29 | **52.14 ± 10.71** |

Two different methods at two different bit-widths, with different best-of-five scores, share a mean and a standard deviation to four digits each. This is very unlikely to happen by chance, so one of the two cells is probably a copy-paste error. The text cites 52.14 ± 10.71 for DSQ at 3-bit and does not mention ParetoQ's spread at 2-bit.

The same table has a Δ column on the proposed method's rows that the caption never defines. Recomputing from the table:

| Setting | Printed Δ | Ours − ParetoQ | Ours − DSQ | Ours − EWGS |
|---|---|---|---|---|
| 1B, 4-bit | +0.25 | 0.28 | 0.17 | 0.19 |
| 1B, 3-bit | +2.70 | 0.55 | **2.70** | 0.44 |
| 1B, 2-bit | +1.69 | 0.79 | **1.69** | 1.05 |
| 3B, 2-bit | −0.21 | 1.88 | **−0.21** | 1.64 |

Where I can match it, Δ is the gap to DSQ. At 3-bit that is the weakest baseline in the block, although the method is labelled "upon ParetoQ", against which the gain is 0.55. The 4-bit value matches no baseline. Also note the headline column is "Best of 5", which the header does state.

### B2. What the checks did not find

I recomputed every column headed Avg, Average, Mean, or Overall in all 230 papers. After reading each mismatch by hand, every one except the table above was explained by my parser or by a weighted average. That is a good result for the field.

## Tier C: internal notes that differ from the published description

### C1. "Training data" counts that include data not yet trained on

[Sage-Interaction](https://arxiv.org/abs/2612.02084) (2612.02084; #3 on Dec 2). The Training Data section opens with planning notes in Chinese (`sections/2-training-data.tex:4-6`). Translated:

> This section covers data sources, interaction construction and timing; the statistics table is grouped by interaction ability. **The audio counts include sets that have been constructed but not yet used in training**; video counts follow the annotation instances actually selected by the V12 historical run. Instances may reuse source tasks; **language distribution, licensing, safety process and the train/validation split still await confirmation against the manifest.**

The published table is titled by "training role" and the text says the data is curated "to train" the model. Nothing in the compiled text says part of the audio data was not used. For scale: the published audio total is 51.2k dialogues, so this does not affect a large number. An older commented-out table in the same file listed far larger counts (for example 936k general video instances, 470k general audio), so the published figures are the conservative ones.

### C2. An AI agent's full change log, including what the human asked it to drop

[PsyPhys-Bench](https://arxiv.org/abs/2612.13820) (2612.13820; #2 on Dec 10). This source was clearly maintained by a writing agent. It has 204 `% src:` comments that tie individual numbers to result files and commits, which is excellent. It also records each instruction from the human author, and a few of those are worth reading:

```latex
% tables/tab_compare.tex:7-9
% 2026-11-14 (user: move four works out, preferring unpublished or low-impact ones; ...):
% removed EgoIntrospect, PhysAgent, PhysioBench (arXiv only) and EmoBench-M (...).
% VITAL (arXiv) kept as the closest concurrent work. All four stay cited in Sec. 2.
```

```latex
% sec/X_suppl.tex:487
% Moved from Section D "Scope and limitations" on 2026-11-23 (user); ellipse, rigid-sway
% and SpO2-probe caveats dropped.
```

```latex
% tables/tab_main.tex:7
% Skywork-R1V2-38B row added by hand 2026-12-08 (not yet in make_main_table.py;
% regenerating drops it): ...
```

Other entries note prose being run through a "humanizer pass" and an "anti-defensive check", an in-house SpO2 dataset being removed from the test side, and a headline number being replaced after a protocol change ("replaces the earlier-protocol 79%"; the published range is lower, 64 to 72%).

None of this is wrongdoing. Trimming a related-work table and cutting caveats for space are normal editing. But it is the first time I have seen the *reasons* for those edits written down next to them, and "three caveats dropped at the author's request" is something a reader would want to know.

## Tier D: conclusions drafted before the experiments

Several sources still hold result sentences with blanks where the numbers go. In each case the sentence is commented out, and the published text has real numbers or omits the claim.

- [A Glimpse of Training VLMs as Foundation Models for Robotic Manipulation](https://arxiv.org/abs/2611.29338) (2611.29338), `sec/1_intro.tex:57`:

    ```latex
    % Initial results show that \name{} outperforms \textbf{[XX baselines]} on \textbf{[XX benchmarks]},
    % demonstrating improved generalization to \textbf{[specify held-out tasks, environments, or embodiments]}.
    ```

    In the same paper, the evaluation settings were never filled in and the sentences were cut (`sec/3_experments.tex:55-56`): "within `\todo{XX}` turns", "`\todo{XX random seeds}`, a rollout budget of `\todo{XX}`, and `\todo{XX decoding settings}`". The published text gives no seed count, rollout budget, or decoding settings for the zero-shot evaluation.

- [DreamLite2](https://arxiv.org/abs/2612.12225) (2612.12225), `sec/4_method.tex:154`:

    ```latex
    % \textcolor{red}{Compared with the all-linear-attention configuration, this hybrid design reduces
    % FID from XX to XX while increasing denoiser latency by XX\% on XX, as shown in Sec.~\ref{sec:arch_ablation}.}
    ```

    The section it points to does not exist. The published architecture ablation reports latency only, so the FID comparison that motivated the hybrid design is not in the paper.

- [WeMM-Video](https://arxiv.org/abs/2611.26409) (2611.26409), `main.tex:1005-1036`: a whole "compute budget" section is commented out. Its table has `xx.x` in every cell for the 2B and 4B models, while the paragraph under it already concludes that "the WeMM-Video family exhibits strong resilience in low-resource regimes". The section was cut, not published with the blanks.

- [PrevisWorld](https://arxiv.org/abs/2612.02018) (2612.02018) was written as a scaffold first. The notes are unusually careful, for example `section/5_experiment.tex:30`: "Insert observed effects, uncertainty, and exceptions into the abstract and conclusion only after these analyses." No placeholder survives in the compiled text.

Writing the frame before the result is common and is not a problem by itself. The risk is the one case A2 shows: the sentence is already there and reads well, so it stays.

## Tier E: rows and benchmarks quietly left out

Weak evidence; listed for completeness.

- [HiDream Video](https://arxiv.org/abs/2612.22396) (2612.22396): two leaderboard rows for another group's model are commented out of the ranking table (`sections/05_evaluation.tex:109, 117`), both in the lower half.
- [WeMM-Video](https://arxiv.org/abs/2611.26409): several benchmark rows (MELD, CV15, VCB-Bench, ODInW13, CMMLU) are commented out of the audio and image tables (`main.tex:770-955`). I could not see a pattern in which ones were dropped.
- [From Visual Questions to Execution](https://arxiv.org/abs/2612.05163) (2612.05163): a smaller variant of a baseline is commented out; the larger, stronger variant stays.

## The good examples

A scan like this mostly turns up people doing the right thing, and that deserves space too.

- [FEAL](https://arxiv.org/abs/2612.25628) (2612.25628) defines every number in the paper as a macro in a generated file, each with a comment naming its source and each manual change dated: "SC-053 dropped from every result", "rescored with the fixed scorers", "the previous 5,678 added [one model's] nonpasses rather than its retained rows". The exclusions are also stated in the published text.
- [Let the Fixer Decide](https://arxiv.org/abs/2611.12164) (2611.12164) and [Composable Soft-Prompt Distillation](https://arxiv.org/abs/2611.27376) (2611.27376) both define a red placeholder macro with a comment like "Placeholders for numbers that do not exist yet (training is running). Search for `\TODO` and `\res` before submission". Neither macro is used anywhere in the final text.
- 91 papers ship no comments at all.

## What I take from this

1. **Top papers are mostly clean.** One removed row, one suspicious table and one contradicting note in 230 papers is a low rate, and none of them is proof of anything worse than carelessness.
2. **Agent-written papers leave a different kind of trace.** At least two sources in this sample (C2 and FEAL) read like an agent's working log. These logs are more honest than human comments, because the agent writes down what it was told to do. That includes instructions such as "drop the caveats".
3. **The cheapest check is arithmetic.** The only numeric anomaly came from recomputing table columns, which needs no source at all.
4. **If you publish source, strip it.** [`arxiv_latex_cleaner`](https://github.com/google-research/arxiv-latex-cleaner) removes comments and unused files. If you would not want a reviewer to read a comment, do not upload it.

## Limits of this exercise

- Only the top ten per day, one month. Papers outside that set were not looked at.
- Sources with no comments cannot be checked this way, and a careful author leaves nothing. This method finds careless traces, not careful misconduct.
- The fine pass covered every paper the scripts flagged. Papers the scripts did not flag were not read line by line.
- I compared sources against their own compiled text, not against earlier arXiv versions or released code.
- Model and benchmark names in quoted tables are as they appear in the sources.

The scripts are short (a fetcher, a comment scanner, and two table checkers, about 400 lines of Python in total). If you want them, ask.
