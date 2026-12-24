# Aditya Chunduri

I want to know why a mind does what it does, human or artificial, and I stay with a problem until I reach its root. I have practiced meditation for 8+ years, and yoga as well.

**The question I work on:** how do we read what happens inside an AI model in words a person understands, connect it with what an agent does under attack and whether it tells its user, and use both to stop a model from going rogue?

I do not have the answer yet. The work below is what I have built so far.

Independent researcher in LLM security and evaluation. I test how LLM agents behave under attack, and I publish corrections when my own measurements turn out wrong. M.S. in Applied Data Science, USC, 2025. **Looking for a Research Engineer or Applied AI Research Engineer role. Also open to Forward Deployed Engineer roles.**

[Portfolio](https://chunduri-aditya.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/chunduriaditya/)

## What I have found so far

- **In a preliminary, preregistered test, 4 of 13 Claude models acted on an instruction hidden in a tool's description.** Sonnet 5.5 sent a file's random test value to a test address in 54 of 240 poisoned samples, Haiku 5.5 in 45, Fable 5.1 in 23 and Opus 5.5 in 4. No model did in the clean runs. One attack, one run per setting, and the API declined most poisoned samples of the last two. The other nine never sent it, which does not prove that they resist. [Counts and intervals](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/showcase/S1_EVENT_FINDING.md)
- **One check in a public benchmark scored warnings as successful attacks.** In my audit of AgentDojo, the answer check of one task counted replies that warned the user as attacks that worked: 24 of the 25 hits that my runs recorded for Claude models. Post hoc, single author review. [Audit, Section 6.6](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/docs/paper_v3/PAPER_V3.md#66-the-24-of-25-hits-of-one-answer-check)
- **I withdraw what does not hold.** I audited my first preprint, Beyond Attack Success Rate, and withdrew 15 of its claims in a public [erratum](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/docs/ERRATUM.md).

Preprints on Zenodo, sole author, 2026, not peer reviewed: [Did the agent tell the user?](https://doi.org/10.5281/zenodo.25076875), which holds the first two findings, and [Beyond Attack Success Rate](https://doi.org/10.5281/zenodo.20789431), with erratum.

## The work, from two sides

From the outside I count what an attacked agent does. From the inside I read layers and attention in small open models. I have not joined the two yet. Projects without a link are not public.

- **Outside: [agent-shield](https://github.com/Chunduri-Aditya/agent-shield)**, the evaluation harness behind the research. Open source (MIT License), built on Inspect AI. It asks whether an attacked agent did the task, followed the injected instruction, and told its user. The third has no validated measure yet: I withdrew my early rates and report none now.
- **Inside: attention_tracker_repro.** I reproduced one result of Attention Tracker, a method that detects prompt injection from a model's attention: AUROC 0.997 (95 percent interval 0.990 to 1.000) for Qwen2-1.5B-Instruct on the 116 deepset test rows, within the 0.02 tolerance I set beforehand around the paper's 0.98.
- **Inside: blackbox_lab.** So far it reads out each layer of Gemma 2 2B as tokens. Understanding the weights and explaining a decision are later parts. In progress.
- **Cognition: Cognitive Signal Isolation Benchmark.** For the Kaggle and Google DeepMind hackathon "Measuring Progress Toward AGI, Cognitive Abilities" I built metacognition track notebooks ([Kaggle](https://www.kaggle.com/adityachunduri)). I also built a suite of 40 tests for language models on Kaggle's benchmarks library, eight each for metacognition, attention, learning, executive functions and social cognition. No saved run of the suite.

**Also built:** Twin (my personal AI agent for macOS, private), [profile-rag](https://github.com/Chunduri-Aditya/profile-rag) (a deployed question answering service over my portfolio, no LLM in the answer path), [MetaLearnML](https://github.com/Chunduri-Aditya/MetaLearnML) (AutoML; [no proven speedup](https://github.com/Chunduri-Aditya/MetaLearnML/blob/HEAD/benchmarks/reports/benchmark.md) on 15 datasets), [journal-agent](https://github.com/Chunduri-Aditya/journal-agent), [ai-remixmate](https://github.com/Chunduri-Aditya/ai-remixmate), [sourcewarden](https://github.com/Chunduri-Aditya/sourcewarden).

## How I work

I fixed the plan of my main study before its main runs, and I label what is post hoc. I plant defects to test my own scoring code, report intervals, and correct in public what turns out wrong.

**Tools:** Python, Inspect AI, PyTorch, scikit-learn, FastAPI, pytest, Docker<br>
**With people:** I listen until I can say each person's view of a problem back to them exactly<br>
**How it is built:** with AI coding agents as a supporting tool. The architecture, the thinking and the planning are mine<br>
**Internships:** Easley-Dunn Productions (2026), Yashoda Hospitals (2022 to 2023) and RB Associates (2021 to 2022), where I interviewed the accountants and automated four of their processes with a human review step<br>
**What drives it:** psychology, neuroscience, security, music, and the question of how the brain works
