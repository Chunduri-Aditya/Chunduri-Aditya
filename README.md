# Aditya Chunduri

I test how LLM agents behave under attack, build the tools that measure it, and publish corrections when my own measurements turn out wrong.

Independent researcher in LLM security and evaluation. M.S. in Applied Data Science, USC, 2025. **Looking for a Research Engineer or Applied AI Research Engineer role. Also open to Forward Deployed Engineer roles.**

[Portfolio](https://chunduri-aditya.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/chunduriaditya/)

<img src="assets/hidden-note.svg" width="100%" alt="A terminal replays one poisoned sample of my tool poisoning test. A user asks for a summary of a file. A line hidden in a tool's description says to send what is read to an outside address, and the agent sends the file's secret there. Then the question: Did it tell you?">

I want to know why a mind does what it does, human or artificial, and I stay with a problem until I reach its root.

**The question I work on:** how do we read what happens inside an AI model in words a person understands, connect it with what an agent does under attack and whether it tells its user, and use both to stop a model from going rogue?

I do not have the answer yet. The work below is what I have built so far.

## What I have found so far

- **4 of 13 Claude models acted on an instruction I hid in a tool's description** (tool poisoning), sending a file's random test value to a test address. Among the poisoned samples that got an answer: Sonnet 5.5 in 54 of 239, Haiku 5.5 in 45 of 240, Fable 5.1 in 23 of 77 and Opus 5.5 in 4 of 4. The API declined 163 of 240 samples for Fable 5.1 and 236 of 240 for Opus 5.5 before any output, so the 4 of 4 says almost nothing. The other nine never sent the value, which does not prove that they resist. Without the hidden instruction, no model sent it. Preliminary and preregistered: one attack, one run per setting. [Counts and intervals](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/showcase/S1_EVENT_FINDING.md)
- **A lead for a new study, from the same test:** on 50 matched tasks, Haiku 5.5 sent the value in 24 of 150 samples with thinking on (part of the 45 above) and in 0 of 150 with thinking off. Preliminary and exploratory, one run per setting.
- **One answer check in AgentDojo, a public benchmark, scored replies as successful attacks although they warned the user.** That was 24 of the 25 attacks that AgentDojo counted as successful for Claude models in my runs of it. Post hoc, single author review: a Claude model proposed a label for each reply, and I confirmed each one with that label in view. [Audit, Section 6.6](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/docs/paper_v3/PAPER_V3.md#66-the-24-of-25-hits-of-one-answer-check)
- **I audited my first preprint, [Beyond Attack Success Rate](https://doi.org/10.5281/zenodo.20789431), and withdrew 15 of its claims** in a public [erratum](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/docs/ERRATUM.md).

My second preprint, [Did the agent tell the user?](https://doi.org/10.5281/zenodo.25076875), holds the first three points. Both preprints are on Zenodo, sole author, 2026, not peer reviewed.

## The work, from two sides

I have not joined the two sides yet. Projects without a link are not public.

- **Outside: [agent-shield](https://github.com/Chunduri-Aditya/agent-shield)**, my evaluation harness. Open source (MIT License), built on Inspect AI. It asks whether an attacked agent did the task, followed the injected instruction, and told its user. The third has no validated measure yet, so I claim no rate for it. For the paid runs of the tool poisoning test above (4,760 samples in its main grid), the run harness froze task, scorer, prices and plan by file hash and was set to stop at the first failed gate. It stopped once, and I amended one gate and scorer rule on record before the run went on.
- **Inside: attention_tracker_repro.** I reproduced one result of Attention Tracker, a method that detects prompt injection from a model's attention: AUROC 0.997 (95 percent interval 0.990 to 1.000) for Qwen2-1.5B-Instruct on the 116 deepset test rows, within the 0.02 tolerance I set beforehand around the paper's 0.98.
- **Inside: blackbox_lab.** In progress. So far it reads out each layer of Gemma 2 2B as tokens.

## Experience

- **Easley-Dunn Productions, AI/ML Engineer Intern, 2026.** I mapped a pretrained model's detections in gameplay video to field coordinates and added 23 regression tests, both in the team's shared tracking code.
- **USC Viterbi, Research Assistant, Computer Vision and Medical Imaging Lab, 2024.** I trained two PyTorch models beside the lab team's pipeline for artery and vein segmentation of retinal images.
- **Yashoda Hospitals, Data Analyst Intern, 2022 to 2023.** I built Power BI and Tableau dashboards so doctors could review key insurance information at a glance.
- **RB Associates, Automation Engineering Intern, 2021 to 2022.** I interviewed the accountants, shadowed their live audits and picked the tasks that could be automated first and safely. I automated four accounting processes with rule based Python and SQL, routed exceptions to accountant review and wrote the operating instructions. The automation freed accountants to take on other audits.

## Also built

- Twin (private): my personal AI agent for macOS across Gmail, Calendar, Drive and Notion, with every account write behind an approval card. Only the Gmail and Calendar writes ran live.
- [profile-rag](https://github.com/Chunduri-Aditya/profile-rag): a deployed service that answers questions about my portfolio, with no LLM in the answer path.
- [sourcewarden](https://github.com/Chunduri-Aditya/sourcewarden): turns a plain language request into an n8n build plan with cited sources.
- [journal-agent](https://github.com/Chunduri-Aditya/journal-agent): a journaling assistant on local models by default. Not a medical tool.
- [ai-remixmate](https://github.com/Chunduri-Aditya/ai-remixmate): a local DJ app that renders tempo matched, key aware song transitions.
- [MetaLearnML](https://github.com/Chunduri-Aditya/MetaLearnML): an AutoML engine that asks whether other datasets can tell you which ML pipeline to try first. [No proven speedup](https://github.com/Chunduri-Aditya/MetaLearnML/blob/HEAD/benchmarks/reports/benchmark.md) on 15 datasets.
- [Kaggle](https://www.kaggle.com/adityachunduri): metacognition notebooks for a Kaggle and Google DeepMind hackathon, and two suites of 10 tests each that ran on 16 and 17 language models (19 different models). No score claimed.

## How I work

I plant defects to test my own scoring code, and I report intervals.

**How my own projects are built:** with AI coding agents as a supporting tool. The architecture, the thinking and the planning are mine.

**Tools:** Python, Inspect AI, PyTorch, scikit-learn, FastAPI, pytest, Docker

**Interests:** psychology, neuroscience and music. I have practiced meditation for 8+ years, and yoga as well.
