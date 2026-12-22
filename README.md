# Faisal Hussain

I build Python backends and applied AI systems. I'm a B.Tech student at IIIT Bhopal (class of 2027), open to internships and early-career roles in backend engineering and applied AI.

[Resume](https://drive.google.com/file/d/1kpFDnXdEAKtrX0i8UqVG8w2dEXf3t7MA/view) · [LinkedIn](https://www.linkedin.com/in/faisal-hussain-199221282/) · [X](https://x.com/FaisalHuss7900)

## Projects

### [MindCache](https://github.com/faisalhussain-devs/MindCache)

An open-source organizational memory system for AI agents. MindCache tracks active and superseded decisions, checks and reorganizes its topic tree as it grows, and refreshes affected parent summaries from changes in their child topics. It classifies each query to decide what to retrieve and how much context to give each memory type.

[Architecture](https://github.com/faisalhussain-devs/MindCache/blob/collapsed_tree/docs/architecture.md) · [BEAM evaluation](https://github.com/faisalhussain-devs/MindCache/blob/collapsed_tree/docs/evaluation.md) · [Demo](https://www.youtube.com/watch?v=wcTQkyN1CoM)

### [Product Comparator](https://github.com/faisalhussain-devs/Product_Comparator)

I trained a hierarchical Transformer to extract aspects, sub-aspects, and sentiment from noisy product reviews, plus a separate model to rank reviews by usefulness. I tuned per-class thresholds with Optuna and built a 0–100 evidence confidence score for each sub-aspect, with separate weighting experiments for resampling and noise.

[Model and evaluation](https://github.com/faisalhussain-devs/Product_Comparator#20-evaluation) · [Confidence experiments](https://github.com/faisalhussain-devs/Product_Comparator/tree/main/experiments/confidence)

## Open source

**[Local Deep Research](https://github.com/LearningCircuit/local-deep-research)** · [7 merged PRs](https://github.com/LearningCircuit/local-deep-research/pulls?q=is%3Apr+is%3Amerged+author%3Afaisalhussain-devs)

- [#6545](https://github.com/LearningCircuit/local-deep-research/pull/6545) Isolated image OCR from the web process and loaded document parsers on demand.
- [#8582](https://github.com/LearningCircuit/local-deep-research/pull/8582) Redacted credentials in GitHub API error logs while preserving HTTP diagnostics.
- [#8965](https://github.com/LearningCircuit/local-deep-research/pull/8965) Kept database-backed requests responsive during concurrent uploads with a dedicated two-worker executor.

<details>
<summary>Four more merged PRs</summary>

- [#8564](https://github.com/LearningCircuit/local-deep-research/pull/8564) Preserved retryable OpenAlex failures across PDF downloader fallbacks.
- [#6244](https://github.com/LearningCircuit/local-deep-research/pull/6244) Normalized structured LLM responses for LangGraph observations and synthesis.
- [#6013](https://github.com/LearningCircuit/local-deep-research/pull/6013) Isolated SQLite connections for concurrent journal scoring.
- [#5904](https://github.com/LearningCircuit/local-deep-research/pull/5904) Preserved citation-marker counts when citation processing fell back to the raw answer.

</details>

## Writing

- [Why retrieving more wasn't working](https://medium.com/@faisaliitian/i-built-an-ai-memory-system-because-just-retrieve-more-wasnt-working-0b1dc9a60c01)
- [Building MindCache](https://medium.com/@faisaliitian/building-mindcache-designing-an-agentic-memory-system-for-long-term-ai-7359e0cf6e2a)
- [What debugging retrieval taught me about ingestion](https://medium.com/@faisaliitian/i-spent-weeks-debugging-retrieval-the-problem-was-ingestion-d654ab4cd962)
