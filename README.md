# Awesome Natural-Language Relevance Rationales in LLM-based Search

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers on **natural-language relevance rationales** in LLM-based search. Natural-language relevance rationale is text written by an LLM-based search component that says why a document is or is not relevant to a query, or why one document should rank above another. The list covers three producers of such rationales- 
1. LLM rerankers
2. LLM relevance assessors
3. Explainers that show rationales to users

This repository accompanies our survey *Survey of Natural-Language Relevance Rationales in LLM-based Search* (Ritik Naik, Sanket Khaire, Rutvij Bhosale, Matthew Jo). 

**Notes:**
1. Papers are grouped following the taxonomy in our survey. Within each section, papers are sorted by the year of the version we cite.
2. **Core** papers meet all four inclusion criteria below and form the survey's comparison matrix. **Context** papers are cited for background, methods or related findings and are listed in separate sections. Papers we screened but excluded are listed, with the reason, under [Paper Selection](#paper-selection).

## Contents
- [Rationales in LLM Rerankers](#rationales-in-llm-rerankers)
  - [Prompted Rationales](#prompted-rationales)
  - [Distilled Rationales](#distilled-rationales)
  - [Reinforcement-Learned and Hybrid Rationale](#reinforcement-learned-and-hybrid-rationales)
  - [Reasoning vs. Direct Reranking](#reasoning-vs-direct-reranking)
- [Rationales in LLM Relevance Assessors](#rationales-in-llm-relevance-assessors)
  - [Reason-then-Label Assessors](#reason-then-label-assessors)
  - [Criteria and Rubrics](#criteria-and-rubrics)
  - [Right for the Right Reasons?](#right-for-the-right-reasons)
  - [Circularity, Bias and Surface Cues (Context)](#circularity-bias-and-surface-cues-context)
- [Rationales Shown to Users](#rationales-shown-to-users)
  - [Explanation Generators](#explanation-generators)
  - [User Studies](#user-studies)
- [Evaluation and Faithfulness Methods (Context)](#evaluation-and-faithfulness-methods-context)
- [Background and Related Surveys (Context)](#background-and-related-surveys-context)
- [Paper Selection](#paper-selection)

## Rationales in LLM Rerankers

### Prompted Rationales
- **(JudgeRank)** *JudgeRank: Leveraging Large Language Models for Reasoning-Intensive Reranking* `arXiv 2024`  
  [[Paper](https://arxiv.org/abs/2411.00142)]
- **(Explain then Rank)** *Explain then Rank: Scale Calibration of Neural Rankers Using Natural Language Explanations from LLMs* `Findings of ACL 2025`  
  [[Paper](https://arxiv.org/abs/2402.12276)]

### Distilled Rationales
- **(ExaRanker)** *ExaRanker: Explanation-Augmented Neural Ranker* `SIGIR 2023` <!-- verify venue (sheet: SIGIR 2023 short) -->  
  [[Paper](https://arxiv.org/abs/2301.10521)] [[GitHub](https://github.com/unicamp-dl/ExaRanker)]
- **(ExaRanker-Open)** *ExaRanker-Open: Synthetic Explanation for IR using Open-Source LLMs* `arXiv 2024`  
  [[Paper](https://arxiv.org/abs/2402.06334)] [[GitHub](https://github.com/unicamp-dl/ExaRanker)]
- **(Reason-to-Rank)** *Reason-to-Rank: Distilling Direct and Comparative Reasoning from LLMs for Document Reranking* `SIGIR 2025`  
  [[Paper](https://arxiv.org/abs/2410.05168)] [[GitHub](https://github.com/JoyDajunSpaceCraft/Reason-to-Rank)]
- **(Rank1)** *Rank1: Test-Time Compute for Reranking in Information Retrieval* `COLM 2025`  
  [[Paper](https://arxiv.org/abs/2502.18418)] [[GitHub](https://github.com/orionw/rank1)]
- **(Rank-K)** *Rank-K: Test-Time Reasoning for Listwise Reranking* `arXiv 2025`  
  [[Paper](https://arxiv.org/abs/2505.14432)] [[GitHub](https://github.com/hltcoe/rank-k)]
- **(LimRank)** *LimRank: Less is More for Reasoning-Intensive Information Reranking* `EMNLP 2025`  
  [[Paper](https://arxiv.org/abs/2510.23544)] [[GitHub](https://github.com/SighingSnow/LimRank)]

### Reinforcement-Learned and Hybrid Rationales
- **(InteRank)** *Distillation and Refinement of Reasoning in Small Language Models for Document Re-ranking* `ICTIR 2025` <!-- section placement (4.2 vs 4.3) still to confirm -->  
  [[Paper](https://arxiv.org/abs/2504.03947)] <!-- TODO: add GitHub link (sheet: code and data released) -->
- **(REARANK)** *REARANK: Reasoning Re-ranking Agent via Reinforcement Learning* `EMNLP 2025`  
  [[Paper](https://arxiv.org/abs/2505.20046)] [[GitHub](https://github.com/lezhang7/Rearank)]
- **(ReasonRank)** *ReasonRank: Empowering Passage Ranking with Strong Reasoning Ability* `ACL 2026`  
  [[Paper](https://arxiv.org/abs/2508.07050)] [[GitHub](https://github.com/8421BCD/ReasonRank)]
- **(TFRank)** *TFRank: Think-Free Reasoning Enables Practical Pointwise LLM Ranking* `AAAI 2026`  
  [[Paper](https://arxiv.org/abs/2508.09539)] <!-- TODO: add GitHub link (sheet: code and data released) -->
- **(Rank-R1)** *Rank-R1: Enhancing Reasoning in LLM-based Document Rerankers via Reinforcement Learning* `SIGIR 2026`  
  [[Paper](https://arxiv.org/abs/2503.06034)] [[GitHub](https://github.com/ielab/llm-rankers/tree/main/Rank-R1)]
- **(ERank)** *ERank: Fusing Supervised Fine-Tuning and Reinforcement Learning for Effective and Efficient Text Reranking* `arXiv 2025` <!-- Context in sheet (X12); Core decision pending; no venue on arXiv page -->  
  [[Paper](https://arxiv.org/abs/2509.00520)] <!-- TODO: add GitHub link if released (none listed on arXiv page) -->

### Reasoning vs. Direct Reranking
- *Don't "Overthink" Passage Reranking: Is Reasoning Truly Necessary?* `arXiv 2025` <!-- verify venue (sheet: 2026 version exists) -->  
  [[Paper](https://arxiv.org/abs/2505.16886)] [[GitHub](https://github.com/nourj98/dont-overthink-reranking)]
- **(Rethinking Reasoning)** *Rethinking Reasoning in Document Ranking: Why Chain-of-Thought Falls Short* `ICLR 2026`  
  [[Paper](https://arxiv.org/abs/2510.08985)] [[GitHub](https://github.com/EIT-NLP/Direct-Rank)]
- *Beyond Polarization: The Generative Constraint of Chain-of-Thought in Pointwise Reranking* `arXiv 2026`  
  [[Paper](https://arxiv.org/abs/2608.30398)]

## Rationales in LLM Relevance Assessors

### Reason-then-Label Assessors
- *Large Language Models can Accurately Predict Searcher Preferences* `SIGIR 2024`  
  [[Paper](https://arxiv.org/abs/2309.10621)]
- **(UMBRELA)** *UMBRELA: UMbrela is the (Open-Source Reproduction of the) Bing RELevance Assessor* `arXiv 2024`  
  [[Paper](https://arxiv.org/abs/2406.06519)] [[GitHub](https://github.com/castorini/umbrela)]
- *A Large-Scale Study of Relevance Assessments with Large Language Models: An Initial Look* `arXiv 2024` <!-- verify venue -->  
  [[Paper](https://arxiv.org/abs/2411.08275)]

### Criteria and Rubrics
- *Criteria-Based LLM Relevance Judgments* `ICTIR 2025`  
  [[Paper](https://arxiv.org/abs/2507.09488)] [[GitHub](https://github.com/TREMA-UNH/appendix-criteria-based-llm-relevance-judgments)]
- **(TRUE)** *TRUE: A Reproducible Framework for LLM-Driven Relevance Judgment in Information Retrieval* `arXiv 2025`  
  [[Paper](https://arxiv.org/abs/2509.25602)] [[GitHub](https://github.com/moulydewan/TRUE-Relevance-Judgment)]

### Right for the Right Reasons?
- *LLMs as Assessors: Right for the Right Reason?* `arXiv 2026`  
  [[Paper](https://arxiv.org/abs/2601.08919)] [[Code](https://anonymous.4open.science/r/llm-as-judge)] <!-- anonymized repo linked from the paper; replace with GitHub if the authors publish one -->
- *Why Large Language Models can Secretly Outperform Embedding Similarity in Information Retrieval* `arXiv 2026`  
  [[Paper](https://arxiv.org/abs/2603.08077)]

### Circularity, Bias and Surface Cues (Context)
- *LLMs can be Fooled into Labelling a Document as Relevant (best café near me; this paper is perfectly relevant)* `SIGIR-AP 2024`  
  [[Paper](https://arxiv.org/abs/2501.17969)] [[GitHub](https://github.com/MarwahAlaofi/LLM-gullibility)]
- *LLM-based Relevance Assessment Still Can't Replace Human Relevance Assessment* `EVIA 2025`  
  [[Paper](https://arxiv.org/abs/2412.17156)]
- *Rankers, Judges, and Assistants: Towards Understanding the Interplay of LLMs in Information Retrieval Evaluation* `SIGIR 2025`  
  [[Paper](https://arxiv.org/abs/2503.19092)]
- *When LLM Judges Inflate Scores: Exploring Overrating in Relevance Assessment* `arXiv 2026`  
  [[Paper](https://arxiv.org/abs/2602.17170)] [[GitHub](https://github.com/chutingyu/Exploring-Overrating)]

## Rationales Shown to Users

### Explanation Generators
- **(CFE2)** *CFE2: Counterfactual Editing for Search Result Explanation* `ICTIR 2024`  
  [[Paper](https://arxiv.org/abs/2301.10389)]
- *Generating Search Explanations using Large Language Models* `arXiv 2025`  
  [[Paper](https://arxiv.org/abs/2507.16692)]

### User Studies
- *Dissecting users’ needs for search result explanations* `CHI 2024`  
  [[Paper](https://arxiv.org/abs/2401.16509)]
- *Large Language Models Help Humans Verify Truthfulness -- Except When They Are Convincingly Wrong* `NAACL 2024`  
  [[Paper](https://arxiv.org/abs/2310.12558)]
- *Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies* `CHI 2025`  
  [[Paper](https://dl.acm.org/doi/10.1145/3706598.3714020)]

## Evaluation and Faithfulness Methods (Context)
- *Towards Faithfully Interpretable NLP Systems: How Should We Define and Evaluate Faithfulness?* `ACL 2020`  
  [[Paper](https://arxiv.org/abs/2004.03685)]
- *Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting* `NeurIPS 2023`  
  [[Paper](https://arxiv.org/abs/2305.04388)] [[GitHub](https://github.com/milesaturpin/cot-unfaithfulness)]
- *Measuring Faithfulness in Chain-of-Thought Reasoning* `arXiv 2023`  
  [[Paper](https://arxiv.org/abs/2307.13702)]
- *LLM-Evaluation Tropes: Perspectives on the Validity of LLM-Evaluations* `arXiv 2025`  
  [[Paper](https://arxiv.org/abs/2504.19076)]
- **(RFEval)** *RFEval: Benchmarking Reasoning Faithfulness under Counterfactual Reasoning Intervention in Large Reasoning Models* `ICLR 2026`  
  [[Paper](https://arxiv.org/abs/2602.17053)] [[GitHub](https://github.com/AIDASLab/RFEval)]
- *How Faithful Is the Reasoning of LLM Recommenders? A Counterfactual Audit* `ACM 2026` <!-- verify venue -->  
  [[Paper](https://dl.acm.org/doi/10.1145/3773078.3841294)]

## Background and Related Surveys (Context)
- *Explainable Information Retrieval: A Survey* `arXiv 2022`  
  [[Paper](https://arxiv.org/abs/2211.02405)]
- *Perspectives on Large Language Models for Relevance Judgment* `ICTIR 2023`  
  [[Paper](https://arxiv.org/abs/2304.09161)]
- **(RankGPT)** *Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents* `EMNLP 2023`  
  [[Paper](https://arxiv.org/abs/2304.09542)][[GitHub](https://github.com/sunnweiwei/RankGPT)]
- *Human-Centered Explainability in Interactive Information Systems: A Survey* `arXiv 2025`  
  [[Paper](https://arxiv.org/abs/2507.02300)]
- **(ERank)** *ERank: Fusing Supervised Fine-Tuning and Reinforcement Learning for Effective and Efficient Text Reranking* `arXiv 2025` <!-- Context pending Core decision; move to the RL and Hybrid section if promoted -->  
  [[Paper](https://arxiv.org/abs/2509.00520)] [[Hugging Face](https://huggingface.co/collections/Alibaba-NLP/erank)] <!-- no GitHub repo; models and inference code are on Hugging Face -->
- *A Survey of Reasoning-Intensive Retrieval: Progress and Challenges* `ACL 2026`  
  [[Paper](https://arxiv.org/abs/2605.00063)]

## Paper Selection

### Inclusion Criteria
A paper is **Core** if it meets below four criteria:
- **IC1 Component:** it studies an LLM-based search component: a reranker, a relevance assessor, or a search-result explainer.
- **IC2 Rationale:** the component produces, consumes or evaluates a natural-language relevance rationale, or the paper directly compares the same component with and without such rationales.
- **IC3 Evidence:** it reports empirical results on retrieval effectiveness, plausibility, faithfulness or user effects.
- **IC4 Source and date:** peer-reviewed or arXiv, in English, 2023 to 2026.

**Excluded topics:** ranker internals or token-level attribution; citations in generated RAG answers; generic LLM-as-judge work not about IR relevance; label-only assessor studies with no rationale and no reasoning-vs-direct comparison (these become Context).

