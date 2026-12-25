# Socrates AI / Computational Epistemic Dynamics

**Problem:** A fluent answer is not evidence that reasoning is correct. Combining AI models without explicit rules can hide contradictory evidence and missing judgments.

**Approach:** I designed and iterated on a governed multi-agent workflow: independent contributions, critique, revision, peer evaluation, deterministic assembly, and council ratification. The CED coordinator governs routing, schemas, quorum and auditability rather than inventing semantic judgments.

**Verification focus:** Missing or invalid scores should remain missing; a failed provider should remain visible. Exact model labels and reproducibility must be checked independently. The public README documents an offline deterministic demonstration. I reran the documented demo on 25 December 2026 at commit `8384447660cae0d3e76b4921faa95dde8da1adb9` with no live credentials: process exit 0, seven phases completed, four simulated agents, fifteen moves, 42 of 42 expected simulated peer-score slots collected, and a ratified result for that specific fixture. The demonstration uses FakeProvider, so the scores and ratification are protocol outputs, not proof of factual quality or new live-model results. The full pytest suite was not rerun in this environment.

**Work demonstrated:** System design, Python-based AI tooling, provider integration review, structured validation, product requirements and verification strategy.

**Evidence:** [Source and README](https://github.com/lio1988/Socrates-AI).

**Run the [interactive browser demonstration](https://socrates-ai-demo.obamamichel2020.chatgpt.site/):** The actual canonical Python demo runs locally in the browser with the original simulated provider. A browser check on 25 December completed the same seven phases, four simulated agents, fifteen moves and 42 of 42 fixture score slots; the fixture ratified. No live model calls or truth/quality claims.

**Try the working offline demo:** Clone the public repository, install its dependencies, then run `python -m backend.dialogues.demo`. No live provider key is needed for this deterministic fixture.

**Status:** Functional offline research system; additional live-provider and end-to-end evaluation validation pending.
