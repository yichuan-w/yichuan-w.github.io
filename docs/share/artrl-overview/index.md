# ArtRL Overview: launch thread draft

Tweet 1's first ~280 characters show on mobile before "Show more", so its key numbers sit in that part.

---

## Tweet 1 🎬 video (46 s launch film; first frame below)

![poster](artrl-film-46s-thumb.jpg)

New paper: ArtRL, RL where every task adapts to the policy, online.

RL alone takes Qwen3.5-9B from 22.2 → 40.2% on Terminal-Bench 2.1, a new open-source SOTA at 9B. 122B-A10B: 42.9 → 56.0%.

the trick: when a task stops teaching, we read its rollouts and rewrite it (instruction, environment, verifier) to match what the policy can do right now, then feed it straight back into RL. 0 extra wall-clock.

the tasks train the agent; the agent's rollouts rewrite the tasks. a concrete step toward recursive self-improvement.

w/ UC Berkeley × Meta Superintelligence Labs × Princeton
🌐 homepage: ArtRL.ai

---

## Tweet 2 (no image)

why? a fixed task pool dies at both ends.

too easy: the policy soon passes every attempt. zero signal, and these tasks saturate fast.
too hard or broken: every attempt fails. zero signal, forever.

curriculum, filtering, and reordering only reshuffle the tasks you already have. none of them can make a task harder than your hardest one.

---

## Tweet 3

![overview](overview_tweet.png)

our take: an all-pass or all-fail group gives zero gradient, but its traces still show where the policy gets stuck or how it breezes through.

so a coding agent reads them and rewrites the task harder or easier. we give it a recipe:
1️⃣ trace-guided rewriting
2️⃣ two-level memory: revision history + results on other tasks → calibrated difficulty
3️⃣ decoupled verification: a 2nd agent writes the verifier without seeing the solution
4️⃣ async refresh: 0 extra wall-clock, 5× faster than synchronous rewriting, plugs into any modern RL stack

---

## Tweet 4

![lineage](lineage_tweet.png)

what does a rewrite actually look like? take one seed: fix an off-by-one in a C IPv4 checksum. 9B solves it 12/12, and fixed-task RL keeps it at 12/12 forever.

ArtRL makes it harder 3 times, each time closer to real software, and each time the policy climbs back. more details in the paper.

---

## Tweet 5

![main results](main_results_2x2.png)

does it scale? yes. 1,235 seed tasks, RL only, no SFT, Terminal-Bench 2.1 avg@5:

• 9B: 22.2 → 40.2 (fixed-task RL 31.0). Tmax-9B, trained on 15K tasks, gets 26.5
• 35B-A3B: 31.7 → 46.1 (fixed 39.6), above the 122B base
• 122B-A10B: 42.9 → 56.0 (fixed 50.8)

1.7–2× the gain of fixed-task RL at every scale. fixed-task RL stalls, and ArtRL keeps climbing.

(figure: a–c are avg@5 over training steps, d is the final pass@5)

---

## Tweet 6

![generalization](gen_tweet.png)

but does it just overfit to LLM-written tasks? no. ArtRL generalizes to OOD agentic benchmarks and unseen harnesses.

trained only on terminal tasks, 9B still gains on held-out benchmarks:
• SWE-bench Pro V2: 40.3 → 57.2 (fixed 54.1)
• AutomationBench: 45.2 → 63.1 (fixed 56.4)

across 4 harnesses it never trained in (OpenHands, mini-SWE-agent, Claude Code, Codex), it beats fixed-task RL by +5 to +11.

---

## Tweet 7

![reward hacking](rhack_tweet.png)

ArtRL also sharply cuts reward hacking, without losing capability.

on Impossible-LiveCodeBench, cheating (e.g. editing the tests) is the only way to pass. ArtRL never passes by cheating, and tries to cheat on 4.2% of tasks: under half of fixed-task RL (10.7%), 1/5 of the base model (21.4%). its honest pass rate stays the highest: 74.0%.

why? when a hack passes a whole group, the agents see it in the rollouts and harden the task. with fixed tasks, a hackable task stays hackable.

---

## Tweet 8

![code](video_code_frame.png)

all code is open, including the async RL stack we built from scratch on TorchTitan. you can also plug ArtRL into any RL loop in a few lines: Tinker, veRL, TRL, OpenRLHF, or your own. you can try a full loop for $0 on Tinker's free tier.

code: github.com/facebookresearch/ArtRL

what would you plug it into? tell us below 👇

---

## Tweet 9 (no image)

want the full story? the paper and homepage go deep: how each of the 4 designs works, ablations, how tasks change over a run, and many real rewrites. highly recommend a read.

paper: arxiv.org/abs/2612.21970
homepage: artrl.ai
code: github.com/facebookresearch/ArtRL

---

## Tweet 10 (no image; or the video's end card `video_end_frame.png`)

ArtRL is joint work with amazing folks at UC Berkeley @berkeley_ai @BerkeleySky, Meta Superintelligence Labs @metaai & Princeton 🙏

@andylizf @fangz_zzu @JiachengZhu_ML @shuhuayu_ @__tianyu Davide Italiano, Ravi Netravali, @tri_dao @AlexGDimakis @istoica05 @matei_zaharia @profjoeyg

rollouts say much more than a 0/1 reward. feeding that signal back into better tasks is unstoppable: weights and tasks should co-evolve. agents roll out, agents write the next tasks. that's the road to RSI 🔁

---

## Posting playbook (based on github.com/xai-org/x-algorithm)

How the ranker scores a post: `score = Σ weight × P(action)`, with weights in `vm-ranker/params.rs`. The weights that matter here:

| action | weight |
|---|---|
| share via copy link | 20.0 |
| quote | 7.0 |
| reply | 5.0 (×15 boost when the two accounts follow each other) |
| follow author | 4.0 |
| share | 2.1 |
| repost | 1.0 |
| like | 0.7 |
| open link | 0.2 (a small plus; this code has no link penalty) |
| not interested / mute / block / report | −61.8 / −58.8 / −31.2 / −234 |

What follows from this:

1. **Tweet 1 has to stand alone.** `OONRetweetReplyFilter` drops replies from accounts a viewer does not follow, so most non-followers only ever see tweet 1. That is why tweet 1 carries the paradigm, the SOTA number, the plug-in claim, the three institutions, and both links.
2. **Ask coauthors to quote-tweet with their own one-line take, not just repost.** A quote weighs 7 and a repost weighs 1, and each quote pushes the thread to that person's followers.
3. **Reply to every comment in the first hours.** Replies weigh 5, and 15× that between accounts that follow each other. Tweet 8 ends with a question to invite replies.
4. **Don't post other tweets right before or after.** Author diversity decay (0.5, with a 0.25 floor) discounts each further post from the same author in one viewer's feed.
5. **Upload the video natively** rather than linking YouTube. Watch time counts (video continuation at 0.005 per second), and dwell counts too.
6. **Avoid anything that reads as overclaiming.** "Not interested" and "mute" carry very large negative weights (−61.8, −58.8).

---

## Video suggestions

1. **Put the hook in the first second.** Right now 0–4 s is only the logo animation and the title card. Feeds autoplay muted, so people decide whether to stop scrolling in about a second. Open on the climbing curve with "Fixed RL plateaus. ArtRL keeps climbing.", and save the logo for the end card, which already has it.
2. **Make it readable on a phone.** Chart labels and the pass@5 bars are tiny at phone width. Enlarge the fonts 2–3× and show fewer elements per scene; for example, show the three-scale scene one model at a time.
3. **Consider a 1:1 or 4:5 cut.** A 16:9 video takes a small strip of a mobile feed. A square or vertical version fills more of the screen and holds attention longer.
4. **Fix claims that go beyond the paper:**
   - "Also eliminates reward hacking": the paper says *hacks less*. Successful hacks are 0/309, but attempted hacks are still 4.2%. Use "0 successful hacks" or "hacks less" instead.
   - "SOTA / Open-source best 40.2%": add "at 9B", since that is the scale where the claim holds.
   - "Plug into any RL loop in 4 lines": the README says 5 lines. Use the same number everywhere.
5. **Don't rely on audio** for anything important. The zizz sound effect is fine, but most viewers will have sound off; the text overlays already carry the message, so keep it that way.
