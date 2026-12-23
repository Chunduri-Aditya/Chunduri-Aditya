# Aditya Chunduri

I test how LLM agents behave under attack, and I publish corrections when my own measurements turn out wrong.

Independent researcher in LLM security and evaluation. M.S. in Applied Data Science, USC, 2025. **Open to Research Engineer, Applied AI Research Engineer and Forward Deployed Engineer roles.**

[Portfolio](https://chunduri-aditya.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/chunduriaditya/)

## Research

**[Did the agent tell the user?](https://doi.org/10.5281/zenodo.25076875)** Sole author preprint, 2026, not peer reviewed.

- **Tool poisoning, 13 Claude models, 4,760 samples.** I hid an instruction in a tool's description. Four models sent a file's secret value to a test address, in 4 to 54 of 240 poisoned samples each. No model did in the clean runs. Preliminary: one attack, one run per model, and the API refused most poisoned samples for two of the four. A zero does not prove resistance. [Counts and intervals](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/showcase/S1_EVENT_FINDING.md)
- **AgentDojo audit.** One answer check scored replies that warned the user as successful attacks: 24 of the 25 hits recorded for Claude models. Post hoc, single author review.

**[Beyond Attack Success Rate](https://doi.org/10.5281/zenodo.20789431)** Sole author preprint, 2026, not peer reviewed. I audited my own scoring code and withdrew many of its results in a public [erratum](https://github.com/Chunduri-Aditya/agent-shield/blob/HEAD/docs/ERRATUM.md).

## Projects

- **[agent-shield](https://github.com/Chunduri-Aditya/agent-shield)**: the test bench behind this research, built on Inspect AI.
- **[MetaLearnML](https://github.com/Chunduri-Aditya/MetaLearnML)**: can past datasets tell you which ML pipeline to try first? On 15 datasets, [no proven speedup](https://github.com/Chunduri-Aditya/MetaLearnML/blob/HEAD/benchmarks/reports/benchmark.md).
- **[profile-rag](https://github.com/Chunduri-Aditya/profile-rag)**: answers questions about my portfolio by search, with no LLM.
- **[journal-agent](https://github.com/Chunduri-Aditya/journal-agent)**: a local journaling assistant that checks its own drafts and has a rule based crisis check. Not a medical tool.
- **[ai-remixmate](https://github.com/Chunduri-Aditya/ai-remixmate)**: renders a beat matched, key aware transition between two of your own songs.
- **[sourcewarden](https://github.com/Chunduri-Aditya/sourcewarden)**: plans n8n automations from cited sources, and is designed to hold live changes until a signed approval.

**Methods:** preregistered plans, bootstrap intervals, audits of scoring code<br>
**Tools:** Python, Inspect AI, PyTorch, scikit-learn, FastAPI, pytest, Docker
