<p align="center">
  <img src="assets/banner.png" width="100%" alt="From Organizational Context to Reliable Work: A Survey on Organizational Intelligence of LLM">
</p>

<p align="center">
  <strong>Awesome Organizational Intelligence</strong><br>How can AI use changing organizational records to understand who can act, carry out the work, and verify what changed?
</p>

<p align="center">
  <a href="Organizational%20Intelligence%2012-22.pdf"><img src="assets/badges/paper-pdf.svg" height="28" alt="Paper · PDF"></a>
  <a href="https://www.preprints.org/manuscript/202612.0462"><img src="assets/badges/preprint.png" height="28" alt="Paper · Preprint"></a>
  <a href="https://organizational-intelligence.github.io/"><img src="assets/badges/website.png" height="28" alt="Project · Website"></a>
</p>

<p align="center">
  <a href="https://github.com/organizational-intelligence/Awesome-organizational-intelligence/stargazers"><img alt="GitHub stars" height="20" src="https://img.shields.io/github/stars/organizational-intelligence/Awesome-organizational-intelligence?style=flat-square&amp;logo=github&amp;color=F4B400"></a>
  <a href="#framework"><img src="assets/badges/papers.png" height="20" alt="182 research papers"></a>
  <img src="assets/badges/update.png" height="20" alt="Last update · December 2026">
  <a href="LICENSE"><img src="assets/badges/license.png" height="20" alt="MIT license"></a>
  <a href="https://twitter.com/intent/tweet?text=Awesome%20Organizational%20Intelligence&amp;url=https%3A%2F%2Fgithub.com%2Forganizational-intelligence%2FAwesome-organizational-intelligence"><img src="assets/badges/share.png" height="20" alt="Share on X"></a>
</p>

<p align="center">
  <a href="#intro">Introduction</a> &nbsp;·&nbsp; <a href="#context">Context</a> &nbsp;·&nbsp; <a href="#modeling">Modeling</a> &nbsp;·&nbsp; <a href="#work">Work</a> &nbsp;·&nbsp; <a href="#evolution">Evolution</a> &nbsp;·&nbsp; <a href="#benchmarks">Benchmarks</a> &nbsp;·&nbsp; <a href="#frontiers">Frontiers</a>
</p>

<p align="center">
  <a href="Organizational%20Intelligence%2012-22.pdf">Read the English survey (PDF)</a> &nbsp;·&nbsp; <a href="#citation">Cite the survey</a> &nbsp;·&nbsp; <a href="CONTRIBUTING.md">Contribute a paper</a>
</p>

---

<a name="citation"></a>

## <img src="assets/icons/citation.png" width="26" height="26" align="absmiddle" alt=""> Citation

If you use this taxonomy or benchmark analysis, please cite the survey.

[DOI 10.20944/preprints202612.0462.v1](https://doi.org/10.20944/preprints202612.0462.v1) · [BibTeX file](preprints202612.0462.v1.bib)

```bibtex
@article{202612.0462,
  doi = {10.20944/preprints202612.0462.v1},
  url = {https://doi.org/10.20944/preprints202612.0462.v1},
  year = 2026,
  month = {December},
  publisher = {Preprints},
  author = {Xuekun Zhang and Yu Mi and Yan Wang and Yuzhou Chen and
            Yifan Zhu and Zhixuan Chu and Runze Jiang and Yichen Sun and
            Qirui Liu and Licheng Pan and Han Zheng and Boxuan Wang and
            Yabo Chen and Long Ma and Cheng Deng and Zhizhi Peng and
            Shuaike Dong and Liu Yang and Zhujun Xue and Boran Jin and
            Zhen Wang and Yitong Yang and Zhen Bi and Dongyuan Li and
            Bingyu Zhu and Longtao Huang and Kui Ren},
  title = {From Organizational Context to Reliable Work: A Survey on Organizational Intelligence of LLM},
  journal = {Preprints}
}
```

---

<a name="news"></a>

## <img src="assets/icons/news.png" width="26" height="26" align="absmiddle" alt=""> News

- **December 2026** · This edition brings together the [English manuscript](Organizational%20Intelligence%2012-22.pdf), the chapter-aligned reading list and a [comparison of 30 benchmarks](#benchmarks).
- **November 23, 2026** · The survey’s literature search covers work through this date. Its review includes 182 research studies and 31 related surveys and conceptual frameworks.

<p align="center">
  <img src="assets/figures/timeline.png" width="92%" alt="A bookshelf of representative organizational intelligence studies released from 2023 to 2026">
  <br><sub>Selected studies by release year and primary CMWE dimension, 2023–2026.</sub>
</p>

---

<a name="intro"></a>

## <img src="assets/icons/intro.png" width="26" height="26" align="absmiddle" alt=""> Introduction

Which team should receive access to an employee’s files after a transfer? A draft names Team A. The approved assignment names Team B. The old permissions are still active. Each record tells us something different about the transfer. To act reliably, an AI system must establish which decision is in force, who is authorized to act, and what evidence would show that the handover is complete.

> [!IMPORTANT]
> A correct answer about an organization can still lead to an invalid action. Reliable work requires evidence of who had authority, which state the work reached, and what changed as a result.

This survey studies how language models, multimodal models, and agents can do that work in organizations. Its **CMWE framework** connects four research questions.

| Dimension | Question | In the transfer example |
| --- | --- | --- |
| **C · Organizational Context Grounding** | Which evidence applies to this task, for this user, at this time? | Trace the approved assignment to its source and recover the version it supersedes. |
| **M · Organizational Modeling** | What relationships and rules can the system infer and maintain? | Determine who now supervises the employee and who may authorize access. |
| **W · Organizational Work Patterns** | What can the system do next, and what would establish valid progress? | Check prerequisites, request the access change, and verify its effect. |
| **E · Organizational Evolution** | What should the system learn from the outcome? | Investigate why approval evidence was missed and test any retrieval change on later transfers. |

<p align="center"><img src="assets/figures/overview.png" alt="The four CMWE dimensions connected by evidence, organizational knowledge, work traces, and feedback" width="95%"></p>

An organizational model can guide the search for missing evidence. A work outcome can reveal an outdated rule. These connections explain why a system that retrieves the right document can still take an invalid action, and why a failed action can be informative about more than execution.

---

<a name="contents"></a>

## <img src="assets/icons/contents.png" width="26" height="26" align="absmiddle" alt=""> Table of Contents

<details open>
<summary><strong>Explore the survey</strong></summary>

- [Foundations, Scope, and Related Surveys](#foundations)
- [The CMWE Framework](#framework)
- [Organizational Context Grounding](#context)
  - [Context Acquisition](#c1)
  - [Evidence Structuring](#c2)
  - [Context Maintenance](#c3)
  - [Context Access](#c4)
  - [Context Utilization](#c5)
- [Organizational Modeling](#modeling)
  - [Why Model?](#m-why)
  - [What to Model?](#m-what)
  - [How to Model?](#m-how)
- [Organizational Work Patterns](#work)
  - [Work-State Inference](#w1)
  - [State-Conditioned Work Execution](#w2)
  - [Valid Work-State Transition](#w3)
- [Organizational Evolution](#evolution)
  - [Context Grounding Evolution](#e1)
  - [Organizational Modeling Evolution](#e2)
  - [Work Evolution](#e3)
  - [System Evolution](#e4)
- [Holistic Evaluation](#evaluation)
  - [Benchmarks and Evaluation Environments](#benchmarks)
- [Open Problems and Research Agenda](#frontiers)
- [Related Surveys and Conceptual Frameworks](#related)
- [Citation](#citation)
- [Contributing](#contributing)
- [Star History](#star-history)

</details>

---

<a name="foundations"></a>

## <img src="assets/icons/foundations.png" width="26" height="26" align="absmiddle" alt=""> Foundations, Scope, and Related Surveys

The survey distinguishes four concepts that matter whenever organizational records are incomplete or out of date.

| Concept | Meaning in this survey |
| --- | --- |
| **Organization** | People and artificial agents occupy roles, use shared resources, and coordinate work under rules that distribute authority and responsibility. These assignments and rules can change over time. |
| **Organizational context** | Evidence derived from organizational records and observations. Its relevance and applicability depend on the user, task, and time. A record’s source, access conditions, and period of validity affect how it can be used. |
| **Organizational modeling** | The process of constructing and revising a representation of the organization from the available evidence. Its claims can remain uncertain when a relationship is implicit or a change has not yet been observed. |
| **Organizational intelligence** | The capacity to ground claims in organizational evidence, maintain an understanding of the organization, perform reliable work, and improve these capabilities through experience. |

The review covers research available through **November 23, 2026**. Its corpus contains **182 research papers** (42 core organizational studies and 140 supporting studies) and **31 related surveys and conceptual frameworks**. The review distinguishes studies using real organizational data, settings derived from such data, and simulated settings. These choices affect which claims an evaluation can support.

<a name="framework"></a>

## <img src="assets/icons/framework.png" width="26" height="26" align="absmiddle" alt=""> A Unified Framework for Organizational Intelligence

CMWE organizes papers by the research problem they address. Primary assignments identify each paper’s main contribution. Cross-references connect methods that also inform other problems. For example, a study of how to represent who can approve an action can inform both organizational modeling and the verification of work.

For neighboring treatments of organizational context, memory and governance, see the [31 related surveys and frameworks](#related).

The survey also asks how well these capabilities operate under three conditions that recur across all four dimensions. **Normativity** concerns authority, privacy, and accountability. **Robustness** concerns changing validity, incomplete evidence, and disturbances. **Scalability** concerns the computational, storage, and operational costs of sustaining the work.

**How to read the list.** Each research study has one primary placement. **Bold titles** mark the 42 core organizational studies. The remaining 140 studies contribute supporting methods. A dagger (†) marks the provisional core assignment retained from the manuscript. Expand a subsection’s cross-references to find papers whose main entries live elsewhere. A `code` link points to an author-released implementation. Other labels identify datasets, prompts, examples, project pages, or survey reading lists.

| Primary placement | [Context](#context) | [Modeling](#modeling) | [Work](#work) | [Evolution](#evolution) | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Research studies | 99 | 17 | 45 | 21 | 182 |

<details>
<summary><strong>View the original taxonomy and cross-references (Figures 3 and 4)</strong></summary>

<a href="assets/figures/taxonomy.png"><img src="assets/figures/taxonomy.png" width="95%" alt="Full primary taxonomy of 182 research studies"></a>

*Figure 3. Primary assignments across CMWE.*

<a href="assets/figures/taxonomy_cross_references.png"><img src="assets/figures/taxonomy_cross_references.png" width="95%" alt="Cross-topic index to studies in the manuscript"></a>

*Figure 4. Additional placements by subtopic. Numbers refer to the references in the English PDF.*

</details>

---

<a name="context"></a>

## <img src="assets/icons/context.png" width="26" height="26" align="absmiddle" alt=""> Organizational Context Grounding

An approved assignment and a draft can mention the same people and look equally relevant to a search engine. Their authority and validity differ. Grounding follows evidence from **acquisition** and **structuring** through **maintenance**, **access**, and **utilization**. Each stage preserves information that a later decision may need, from the identity of the source to the record that superseded an earlier version.

<p align="center"><img src="assets/figures/org_context.png" alt="The five grounding functions applied to draft and approved employee assignments" width="95%"></p>

<a name="c1"></a>

### Context Acquisition

Capture evidence across messages, documents, meetings and other sources while retaining its origin.

- <a name="study-p81"></a>`EMNLP-IJCNLP 2019` Doc2EDAG: An End-to-End Document-level Framework for Chinese Financial Event Extraction. [[paper](https://aclanthology.org/D19-1032/)] [[code](https://github.com/shun-zheng/Doc2EDAG)]
- <a name="study-p82"></a>`arXiv 2026` MERRIN: A Benchmark for Multimodal Evidence Retrieval and Reasoning in Noisy Web Environments. [[paper](https://arxiv.org/abs/2604.13418)] [[code](https://github.com/HanNight/MERRIN)]
- <a name="study-p91"></a>`Information Processing & Management 2021` DWIE: An entity-centric dataset for multi-task document-level information extraction. [[paper](https://doi.org/10.1016/j.ipm.2021.102563)] [[code](https://github.com/klimzaporojets/DWIE)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [MMEnterprise-Bench](#study-p10) · [DSV-Mem](#study-p23) · [Smart Roles](#study-p110)

**Supporting** · [AgentDojo](#study-p43) · [OSWorld](#study-p45) · [ColPali](#study-p50) · [M3DocRAG](#study-p51) · [Workflow Mining](#study-p77) · [SAGE-Agent](#study-p100) · [From Questions to Decisions](#study-p101)

</details>

<a name="c2"></a>

### Evidence Structuring

Represent entities, events and the evidence that connects them so that a claim can be traced back to its source.

- <a name="study-p05"></a>`ICDT 2001` Why and Where: A Characterization of Data Provenance. [[paper](https://doi.org/10.1007/3-540-44503-X_20)]
- <a name="study-p13"></a>`arXiv 2024` From Local to Global: A GraphRAG Approach to Query-Focused Summarization. [[paper](https://arxiv.org/abs/2404.16130)] [[code](https://github.com/microsoft/graphrag)]
- <a name="study-p14"></a>`NeurIPS 2024` HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html)] [[code](https://github.com/OSU-NLP-Group/HippoRAG)]
- <a name="study-p15"></a>`ICLR 2024` RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html)] [[code](https://github.com/parthsarthi03/raptor)]
- <a name="study-p76"></a>`PODS 2007` Provenance Semirings. [[paper](https://doi.org/10.1145/1265530.1265535)]
- <a name="study-p84"></a>`Findings of EMNLP 2026` EviDocVLM: Evidence-Aligned Reinforcement Learning for Multi-Page Document Question Answering. [[paper](https://aclanthology.org/2026.findings-emnlp.1448/)]
- <a name="study-p132"></a>`ACL 2026` Mitigating Context Interference for Reliable and Efficient Search Agents. [[paper](https://aclanthology.org/2026.acl-long.160/)] [[code](https://github.com/AmourWaltz/CRRL)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CorporateBench](#study-p07) · [CAROB](#study-p08) · [ENTLORE](#study-p11) · [OrgMemBench](#study-p20) · [Mem++](#study-p21) · [GroupMemBench](#study-p22) · [HERB](#study-p46) · [Era by Eon](#study-p68) · [Grounding Agent Memory](#study-p88) · [Enterprise Security Brain](#study-p109) · [Smart Roles](#study-p110) · [OIDA](#study-p112)

**Supporting** · [The Enterprise Ontology](#study-p02) · [Object-Centric Process Mining](#study-p04) · [A-Mem](#study-p29) · [Zep](#study-p31) · [Navalia](#study-p37) · [Hindsight](#study-p55) · [MemTxn](#study-p57) · [Doc2EDAG](#study-p81) · [HiEvi-RAG](#study-p83) · [User-Centric Evidence Ranking](#study-p85) · [DWIE](#study-p91) · [BEAR](#study-p92) · [MEMO](#study-p94) · [LongCodeZip](#study-p148) · [Scroll](#study-p158) · [MemTrace](#study-p164)

</details>

<a name="c3"></a>

### Context Maintenance

Keep evidence usable as records arrive, change or become obsolete.

- <a name="study-p06"></a>`Academy of Management Review 1991` Organizational Memory. [[paper](https://journals.aom.org/doi/10.5465/amr.1991.4278992)]
- <a name="study-p10"></a>`arXiv 2026` **MMEnterprise-Bench: Evaluating Enterprise Agents over Evolving Multimodal Records**. [[paper](https://arxiv.org/abs/2610.27911)] [[project](https://github.com/mlvlab/MMEnterprise-Bench)]
- <a name="study-p20"></a>`Technical preprint 2026` **OrgMemBench: A Benchmark for Long-Horizon Organizational Memory in AI Agents**. [[paper](https://raw.githubusercontent.com/JackCGardner/OrgMemBench/main/paper/OrgMemBench.pdf)] [[code](https://github.com/JackCGardner/OrgMemBench)]
- <a name="study-p21"></a>`arXiv 2026` **Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents**. [[paper](https://arxiv.org/abs/2610.02002)] [[code](https://github.com/AIDAChip-Inc/mem-plus-plus)]
- <a name="study-p24"></a>`arXiv 2026` LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues. [[paper](https://arxiv.org/abs/2605.12493)] [[code](https://github.com/xiaowu0162/LongMemEval-V2)]
- <a name="study-p25"></a>`ICLR 2025` LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html)] [[code](https://github.com/xiaowu0162/LongMemEval)]
- <a name="study-p26"></a>`ACL 2024` Evaluating Very Long-Term Conversational Memory of LLM Agents. [[paper](https://aclanthology.org/2024.acl-long.747/)] [[code](https://github.com/snap-research/locomo)] [[project](https://snap-research.github.io/locomo/)]
- <a name="study-p28"></a>`UIST 2023` Generative Agents: Interactive Simulacra of Human Behavior. [[paper](https://doi.org/10.1145/3586183.3606763)] [[code](https://github.com/joonspk-research/generative_agents)]
- <a name="study-p29"></a>`NeurIPS 2025` A-Mem: Agentic Memory for LLM Agents. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/19909c36f51abc4856b4560aff3d36d6-Abstract-Conference.html)] [[code](https://github.com/WujiangXu/A-mem)]
- <a name="study-p30"></a>`ECAI 2025` Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory. [[paper](https://doi.org/10.3233/faia251160)] [[code](https://github.com/mem0ai/mem0/tree/7b3abd06d0e083bf8f355d5794c3db2e2748209e/evaluation)]
- <a name="study-p31"></a>`arXiv 2025` Zep: A Temporal Knowledge Graph Architecture for Agent Memory. [[paper](https://arxiv.org/abs/2501.13956)] [[code](https://github.com/getzep/zep-papers/tree/main/kg_architecture_agent_memory)] [[project](https://github.com/getzep/zep-papers)]
- <a name="study-p32"></a>`ICLR 2026` Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions. [[paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract-Conference.html)] [[code](https://github.com/HUST-AI-HYZ/MemoryAgentBench)]
- <a name="study-p53"></a>`arXiv 2026` **GateMem: Benchmarking Memory Governance in Multi-Principal Shared-Memory Agents**. [[paper](https://arxiv.org/abs/2606.18829v1)] [[code](https://github.com/rzhub/GateMem)]
- <a name="study-p55"></a>`ACL System Demonstrations 2026` Hindsight: Structured Agent Memory that Retains, Recalls, and Reflects. [[paper](https://aclanthology.org/2026.acl-demo.27/)] [[code](https://github.com/hindsightai/hindsight)]
- <a name="study-p56"></a>`arXiv 2026` TOKI: A Bitemporal Operator Algebra for Contradiction Resolution in LLM-Agent Persistent Memory. [[paper](https://arxiv.org/abs/2606.06240v1)]
- <a name="study-p57"></a>`arXiv 2026` MemTxn: A Transaction Boundary for Source-Supported Updates and Complete-State Recovery in Agent Memory. [[paper](https://arxiv.org/abs/2607.27834v1)]
- <a name="study-p58"></a>`KDD 2026` **Hierarchical Long-Term Semantic Memory for LinkedIn's Hiring Agent**. [[paper](https://doi.org/10.1145/3770855.3818432)]
- <a name="study-p60"></a>`ICLR 2026` LightMem: Lightweight and Efficient Memory-Augmented Generation. [[paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05b72653ec5b473732129829ae04195-Abstract-Conference.html)] [[code](https://github.com/zjunlp/LightMem)]
- <a name="study-p69"></a>`AAAI 2024` MemoryBank: Enhancing Large Language Models with Long-Term Memory. [[paper](https://doi.org/10.1609/aaai.v38i17.29946)] [[code](https://github.com/zhongwanjun/MemoryBank-SiliconFriend)]
- <a name="study-p87"></a>`IISWC 2026` Agent Memory: Characterization and System Implications of Stateful Long-Horizon Workloads. [[paper](https://doi.org/10.1109/iiswc71020.2026.00040)] [[code](https://github.com/Tambe-Lab/agent-memory-profiling)]
- <a name="study-p88"></a>`arXiv 2026` **Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents**. [[paper](https://arxiv.org/abs/2609.11060)]
- <a name="study-p89"></a>`arXiv 2026` Self-GC: Self-Governing Context for Long-Horizon LLM Agents. [[paper](https://arxiv.org/abs/2607.00692)]
- <a name="study-p126"></a>`NeurIPS 2025` Titans: Learning to Memorize at Test Time. [[paper](https://papers.neurips.cc/paper_files/paper/2025/hash/a4ca07aa108036f80cbb5b82285fd4b1-Abstract-Conference.html)]
- <a name="study-p127"></a>`arXiv 2025` End-to-End Test-Time Training for Long Context. [[paper](https://arxiv.org/abs/2512.23675)] [[code](https://github.com/test-time-training/e2e)]
- <a name="study-p138"></a>`AgenticOS Workshop at SOSP 2026` When Agent Context Goes Stale: Incoherence in Volatile Agent Context. [[paper](https://os-for-agent.github.io/papers/AgenticOS_SOSP_2026_paper_31.pdf)] [[code](https://github.com/FFFFFFFANG1/Concord)]
- <a name="study-p151"></a>`arXiv 2026` When Can Agents Forget Their Reasoning? ICLR for Long-Horizon Agent Context Compression. [[paper](https://arxiv.org/abs/2609.29875)]
- <a name="study-p154"></a>`arXiv 2026` Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents. [[paper](https://arxiv.org/abs/2609.32961)]
- <a name="study-p155"></a>`arXiv 2026` Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents. [[paper](https://arxiv.org/abs/2610.31710)] [[code](https://github.com/cai-jianfeng/compact-bench)]
- <a name="study-p157"></a>`Findings of ACL 2026` InfiAgent: An Infinite-Horizon Framework for General-Purpose Autonomous Agents. [[paper](https://aclanthology.org/2026.findings-acl.1787/)] [[code](https://github.com/polyuiislab-admin/infiAgent)]
- <a name="study-p164"></a>`arXiv 2026` MemTrace: State-Consistent Memory for Long-Horizon Coding Agents. [[paper](https://arxiv.org/abs/2610.04838)] [[code](https://github.com/Homy-Xu/MemTrace)]
- <a name="study-p169"></a>`DL4C Workshop at NeurIPS 2025` The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management. [[paper](https://openreview.net/forum?id=OHVzruJl5k)] [[code](https://github.com/JetBrains-Research/the-complexity-trap)]
- <a name="study-p171"></a>`Microsoft Research preprint 2026` Benchmarking Long-Horizon Agent Context Compaction with CompactionBench. [[paper](https://www.microsoft.com/en-us/research/publication/benchmarking-long-horizon-agent-context-compaction-with-compactionbench/)]
- <a name="study-p174"></a>`arXiv 2026` MemRefine: LLM-Guided Compression for Long-Term Agent Memory. [[paper](https://arxiv.org/abs/2606.13177)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CorporateBench](#study-p07) · [GroupMemBench](#study-p22) · [DSV-Mem](#study-p23) · [EnterpriseWorldShift](#study-p64) · [SkillHorizon](#study-p98) · [Enterprise Security Brain](#study-p109) · [OIDA](#study-p112) · [Diviner](#study-p113)

**Supporting** · [Context Language Models](#study-p18) · [MemGPT](#study-p27) · [One Assistant, Many Memories](#study-p54) · [Retrieval vs. Utilization](#study-p59) · [Temporal Database Concepts](#study-p75) · [Know-Evolve](#study-p80) · [ConflictBank](#study-p86) · [CompactionRL](#study-p90) · [Latent Context Managers](#study-p93) · [Beyond Semantic Organization](#study-p96) · [PM-Bench](#study-p97) · [Magentic-One](#study-p107) · [LongDS-Bench](#study-p136) · [When Context Changes](#study-p137) · [AutoCompressors](#study-p145) · [ACON](#study-p152) · [TRACE](#study-p153) · [AgentFold](#study-p156) · [Scroll](#study-p158) · [FoldGRPO](#study-p159) · [PACE](#study-p160) · [SCOPE](#study-p161) · [ACM](#study-p162) · [Explicit Belief States](#study-p163) · [MemAct](#study-p165) · [AgeMem](#study-p166) · [ContextPilot](#study-p167) · [ContextEvo](#study-p168)

</details>

<a name="c4"></a>

### Context Access

Select and deliver evidence for a particular actor, request and point in time.

- <a name="study-p12"></a>`NeurIPS 2020` Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. [[paper](https://proceedings.neurips.cc/paper_files/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)] [[code](https://github.com/huggingface/transformers/tree/main/src/transformers/models/rag)] [[model](https://huggingface.co/facebook/rag-sequence-nq)]
- <a name="study-p18"></a>`arXiv 2026` Context Language Models. [[paper](https://arxiv.org/abs/2609.37725)] [[code](https://github.com/facebookresearch/context-language-models)]
- <a name="study-p27"></a>`arXiv 2023` MemGPT: Towards LLMs as Operating Systems. [[paper](https://arxiv.org/abs/2310.08560)] [[code](https://github.com/letta-ai/letta/tree/1b168a31680102bd2b98e870a9224af15a5fe516)] [[project](https://research.memgpt.ai/)]
- <a name="study-p46"></a>`EMNLP Industry Track 2025` **Benchmarking Deep Search over Heterogeneous Enterprise Data**. [[paper](https://aclanthology.org/2025.emnlp-industry.34/)] [[code](https://github.com/SalesforceAIResearch/HERB)]
- <a name="study-p47"></a>`arXiv 2025` **Enterprise AI Must Enforce Participant-Aware Access Control**. [[paper](https://arxiv.org/abs/2509.14608)] [[project](https://www.microsoft.com/en-us/research/project/fineacl/)]
- <a name="study-p48"></a>`NeurIPS 2025` **Permissioned LLMs: Enforcing Access Control in Large Language Models**. [[paper](https://papers.nips.cc/paper_files/paper/2025/hash/754612bde73a8b65ad8743f1f6d8ddf6-Abstract-Conference.html)]
- <a name="study-p50"></a>`ICLR 2025` ColPali: Efficient Document Retrieval with Vision Language Models. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/99e9e141aafc314f76b0ca3dd66898b3-Abstract-Conference.html)] [[code](https://github.com/illuin-tech/colpali)]
- <a name="study-p51"></a>`Findings Workshop at ICCV 2025` M3DocVQA: Multi-modal Multi-page Multi-document Understanding. [[paper](https://openaccess.thecvf.com/content/ICCV2025W/Findings/html/Cho_M3DocVQA_Multi-modal_Multi-page_Multi-document_Understanding_ICCVW_2025_paper.html)] [[code](https://github.com/bloomberg/m3docrag)] [[M3DocRAG preprint](https://arxiv.org/abs/2411.04952)]
- <a name="study-p52"></a>`Chinese Journal of Electronics 2026` Towards Global Retrieval Augmented Generation: A Benchmark for Corpus-Level Reasoning. [[paper](https://doi.org/10.23919/cje.2025.00.443)] [[data](https://huggingface.co/datasets/QiiLuoo/GlobalQA)]
- <a name="study-p70"></a>`EMNLP Industry Track 2024` Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach. [[paper](https://aclanthology.org/2024.emnlp-industry.66/)]
- <a name="study-p83"></a>`EMNLP 2026` HiEvi-RAG: Hierarchical Evidence-Driven Reasoning for Long Document Understanding. [[paper](https://aclanthology.org/2026.emnlp-main.311/)]
- <a name="study-p85"></a>`EACL 2026` User-Centric Evidence Ranking for Attribution and Fact Verification. [[paper](https://aclanthology.org/2026.eacl-long.340/)] [[code](https://github.com/guyalt3/User-Centric-Evidence-Ranking-for-Attribution-and-Fact-Verification)]
- <a name="study-p92"></a>`EMNLP 2026` BEAR: Budgeted Evidence Allocation for Multi-Document Reasoning. [[paper](https://aclanthology.org/2026.emnlp-main.1348/)]
- <a name="study-p93"></a>`arXiv 2026` LLM Agents Are Latent Context Managers: Eliciting Self-Managed Context via State Proprioception. [[paper](https://arxiv.org/abs/2606.30005)] [[code](https://github.com/binyxu/VISTA)]
- <a name="study-p94"></a>`arXiv 2026` MEMO: Multimodal Evidence Memory Organization for Long-Horizon LLM Agents. [[paper](https://arxiv.org/abs/2609.07471)]
- <a name="study-p139"></a>`EMNLP 2023` Compressing Context to Enhance Inference Efficiency of Large Language Models. [[paper](https://aclanthology.org/2023.emnlp-main.391/)] [[code](https://github.com/liyucheng09/Selective_Context)]
- <a name="study-p140"></a>`EMNLP 2023` LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models. [[paper](https://aclanthology.org/2023.emnlp-main.825/)] [[code](https://github.com/microsoft/LLMLingua)]
- <a name="study-p141"></a>`ACL 2024` LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression. [[paper](https://aclanthology.org/2024.acl-long.91/)] [[code](https://github.com/microsoft/LLMLingua)]
- <a name="study-p142"></a>`Findings of ACL 2024` LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression. [[paper](https://aclanthology.org/2024.findings-acl.57/)] [[code](https://github.com/microsoft/LLMLingua)]
- <a name="study-p143"></a>`ICLR 2024` RECOMP: Improving Retrieval-Augmented LMs with Context Compression and Selective Augmentation. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/bda88ed2892f5e61c9a9bf215c566913-Abstract-Conference.html)] [[code](https://github.com/carriex/recomp)]
- <a name="study-p145"></a>`EMNLP 2023` Adapting Language Models to Compress Contexts. [[paper](https://aclanthology.org/2023.emnlp-main.232/)] [[code](https://github.com/princeton-nlp/AutoCompressors)]
- <a name="study-p146"></a>`ICLR 2024` In-context Autoencoder for Context Compression in a Large Language Model. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/0b276510ec2d3f6613a8b60c41ff0438-Abstract-Conference.html)] [[code](https://github.com/getao/icae)]
- <a name="study-p147"></a>`NeurIPS 2024` xRAG: Extreme Context Compression for Retrieval-augmented Generation with One Token. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c5cf13bfd3762821ef7607e63ee90075-Abstract-Conference.html)] [[code](https://github.com/Hannibal046/xRAG)]
- <a name="study-p148"></a>`ASE 2025` LongCodeZip: Compress Long Context for Code Language Models. [[paper](https://conf.researchr.org/details/ase-2025/ase-2025-papers/121/LongCodeZip-Compress-Long-Context-for-Code-Language-Models)] [[code](https://github.com/YerbaPage/LongCodeZip)]
- <a name="study-p149"></a>`arXiv 2026` SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents. [[paper](https://arxiv.org/abs/2601.16746)] [[code](https://github.com/Ayanami1314/swe-pruner)]
- <a name="study-p150"></a>`EACL 2027 (accepted)` SWE-Pruner Pro: The Coder LLM Already Knows What to Prune. [[paper](https://arxiv.org/abs/2607.18213)] [[code](https://github.com/Ayanami1314/swe-pruner-pro)]
- <a name="study-p158"></a>`arXiv 2026` Context as an Environment: Programmatic Context Management for Long-Horizon Agents. [[paper](https://arxiv.org/abs/2608.21690)] [[code](https://github.com/niceIrene/QwenPaw/tree/scroll-research)]
- <a name="study-p160"></a>`ACL 2026` PACE: Predictive Adaptive Context Extraction for Long-Horizon LLM Agents. [[paper](https://aclanthology.org/2026.acl-long.1252/)]
- <a name="study-p161"></a>`EMNLP Industry Track 2026` SCOPE: Stratum-Coordinated Optimization Pipeline for Efficient Agent Context. [[paper](https://aclanthology.org/2026.emnlp-industry.129/)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CAROB](#study-p08) · [OrgAccess](#study-p09) · [ConfAIde](#study-p19) · [Mem++](#study-p21) · [EnterpriseBench](#study-p33) · [WorkArena++](#study-p35) · [TheAgentCompany](#study-p40) · [Role-Aware Language Models](#study-p49) · [GateMem](#study-p53) · [LinkedIn Hiring Agent](#study-p58) · [Enterprise World Models](#study-p63) · [Era by Eon](#study-p68) · [OIDA](#study-p112)

**Supporting** · [Role-Based Access Control](#study-p03) · [GraphRAG](#study-p13) · [HippoRAG](#study-p14) · [RAPTOR](#study-p15) · [Sufficient Context](#study-p17) · [LongMemEval-V2](#study-p24) · [LongMemEval](#study-p25) · [Mem0](#study-p30) · [Zep](#study-p31) · [One Assistant, Many Memories](#study-p54) · [Hindsight](#study-p55) · [Retrieval vs. Utilization](#study-p59) · [LightMem](#study-p60) · [StarShell](#study-p65) · [MemoryBank](#study-p69) · [HELMET](#study-p71) · [MERRIN](#study-p82) · [Agent Memory Characterization](#study-p87) · [Self-GC](#study-p89) · [OrchBench](#study-p104) · [LongBench](#study-p129) · [BABILong](#study-p131) · [Mitigating Context Interference](#study-p132) · [Evaluating AGENTS.md](#study-p133) · [LOCA-bench](#study-p134) · [Concord](#study-p138) · [When Summaries Distort Decisions](#study-p144) · [When Can Agents Forget Their Reasoning?](#study-p151) · [ACON](#study-p152) · [Beyond Token Savings](#study-p154) · [AgentFold](#study-p156) · [InfiAgent](#study-p157) · [ACM](#study-p162) · [MemTrace](#study-p164) · [MemAct](#study-p165) · [AgeMem](#study-p166) · [ContextPilot](#study-p167) · [ContextEvo](#study-p168) · [The Complexity Trap](#study-p169) · [Same Context, Different Agents](#study-p170) · [CompactionBench](#study-p171) · [TurnCost](#study-p172) · [MemRefine](#study-p174) · [OntoExtend](#study-p176)

</details>

<a name="c5"></a>

### Context Utilization

Use available evidence to draw conclusions within its scope and period of validity.

- <a name="study-p07"></a>`Findings of EMNLP 2026` **CorporateBench: Large-Scale Q&A Benchmarking with Temporal Knowledge Bases**. [[paper](https://aclanthology.org/2026.findings-emnlp.34/)] [[code](https://github.com/Epiq-AI-Labs/CorporateBench)]
- <a name="study-p08"></a>`Findings of EMNLP 2026` **CAROB: A Benchmark for Cross-Artifact and Authority-aware Reasoning over Organizational Bundles**. [[paper](https://aclanthology.org/2026.findings-emnlp.2185/)] [[code](https://github.com/eunbin777/CAROB)]
- <a name="study-p09"></a>`EMNLP 2026` **OrgAccess: A Benchmark for Role-Based Access Control in Organization Scale LLMs**. [[paper](https://aclanthology.org/2026.emnlp-main.1700/)] [[code](https://github.com/respailab/orgaccess)]
- <a name="study-p16"></a>`TACL 2024` Lost in the Middle: How Language Models Use Long Contexts. [[paper](https://aclanthology.org/2024.tacl-1.9/)] [[code](https://github.com/nelson-liu/lost-in-the-middle)]
- <a name="study-p17"></a>`ICLR 2025` Sufficient Context: A New Lens on Retrieval Augmented Generation Systems. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/33dffa2e3d2ab74a783d1a8c292f66d9-Abstract-Conference.html)] [[prompts](https://github.com/hljoren/sufficientcontext)]
- <a name="study-p19"></a>`ICLR 2024` **Can LLMs Keep a Secret? Testing Privacy Implications of Language Models via Contextual Integrity Theory**. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/08305d8b2ddab98932c163ea73df065f-Abstract-Conference.html)] [[code](https://github.com/skywalker023/confAIde)]
- <a name="study-p22"></a>`NeurIPS 2026` **GroupMemBench: Benchmarking LLM Agent Memory in Multi-Party Conversations**. [[paper](https://neurips.cc/virtual/2026/poster/139134)] [[code](https://github.com/UCSB-NLP-Chang/GroupMemBench)]
- <a name="study-p49"></a>`IJCNLP-AACL 2025` **Role-Aware Language Models for Secure and Contextualized Access Control in Organizations**. [[paper](https://aclanthology.org/2025.ijcnlp-long.29/)] [[code](https://github.com/SaeedAlmheiri/role-aware-llm)]
- <a name="study-p54"></a>`arXiv 2026` One Assistant, Many Memories: Benchmarking Real-World Group Assistance When Recall Is Not Enough. [[paper](https://arxiv.org/abs/2611.04867v2)] [[code](https://github.com/Tencent/GroupAssistBench)]
- <a name="study-p59"></a>`MemAgents Workshop at ICLR 2026` Diagnosing Retrieval vs. Utilization Bottlenecks in LLM Agent Memory. [[paper](https://openreview.net/forum?id=cxYbqAtBIz)] [[code](https://github.com/boqiny/memory-probe)]
- <a name="study-p71"></a>`ICLR 2025` HELMET: How to Evaluate Long-Context Language Models Effectively and Thoroughly. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f5332c8273d02729730a9c24dec2135e-Abstract-Conference.html)] [[code](https://github.com/princeton-nlp/HELMET)]
- <a name="study-p86"></a>`NeurIPS 2024` ConflictBank: A Benchmark for Evaluating the Influence of Knowledge Conflicts in LLMs. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/baf4b960d118f838ad0b2c08247a9ebe-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/zhaochen0110/conflictbank)]
- <a name="study-p121"></a>`ICLR 2024` YaRN: Efficient Context Window Extension of Large Language Models. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/874a4d89f2d04b4bcf9a2c19545cf040-Abstract-Conference.html)] [[code](https://github.com/jquesnelle/yarn)]
- <a name="study-p122"></a>`ICLR 2024` LongLoRA: Efficient Fine-tuning of Long-Context Large Language Models. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/211ab571cc9f3802afa6ffff52ae3e5b-Abstract-Conference.html)] [[code](https://github.com/JIA-Lab-research/LongLoRA)]
- <a name="study-p123"></a>`ICML 2024` LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens. [[paper](https://proceedings.mlr.press/v235/ding24i.html)] [[code](https://github.com/microsoft/LongRoPE)]
- <a name="study-p124"></a>`ICML 2025` LongRoPE2: Near-Lossless LLM Context Window Scaling. [[paper](https://proceedings.mlr.press/v267/shang25a.html)] [[code](https://github.com/microsoft/LongRoPE/tree/longrope2)]
- <a name="study-p125"></a>`ICLR 2025` LongPO: Long Context Self-Evolution of Large Language Models through Short-to-Long Preference Optimization. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1332893b662f655660c9abdf793230cf-Abstract-Conference.html)] [[code](https://github.com/DAMO-NLP-SG/LongPO)]
- <a name="study-p128"></a>`ICML 2025` NoLiMa: Long-Context Evaluation Beyond Literal Matching. [[paper](https://proceedings.mlr.press/v267/modarressi25a.html)] [[code](https://github.com/adobe-research/NoLiMa)]
- <a name="study-p129"></a>`ACL 2024` LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding. [[paper](https://aclanthology.org/2024.acl-long.172/)] [[code](https://github.com/THUDM/LongBench)]
- <a name="study-p130"></a>`COLM 2024` RULER: What's the Real Context Size of Your Long-Context Language Models? [[paper](https://proceedings.colm.cc/paper_files/paper/2024/hash/563cd8e6a76b01405ad96dde77f0f073-Abstract-Conference.html)] [[code](https://github.com/NVIDIA/RULER)]
- <a name="study-p131"></a>`NeurIPS 2024` BABILong: Testing the Limits of LLMs with Long Context Reasoning-in-a-Haystack. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c0d62e70dbc659cc9bd44cbcf1cb652f-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/booydar/babilong)]
- <a name="study-p133"></a>`MemAgents Workshop at ICLR 2026` Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? [[paper](https://openreview.net/forum?id=pLi3A8bscP)] [[code](https://github.com/eth-sri/agentbench)]
- <a name="study-p134"></a>`ICML 2026` LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth. [[paper](https://proceedings.mlr.press/v306/zeng26g.html)] [[code](https://github.com/hkust-nlp/LOCA-bench)]
- <a name="study-p137"></a>`arXiv 2026` When Context Changes: Understanding Update Failures in LLMs. [[paper](https://arxiv.org/abs/2609.38866)] [[code](https://github.com/JamesJunyuGuo/CICM)]
- <a name="study-p144"></a>`EMNLP Industry Track 2026` When Summaries Distort Decisions: Information Fidelity in LLM-Compressed Financial Analysis. [[paper](https://aclanthology.org/2026.emnlp-industry.232/)]
- <a name="study-p170"></a>`arXiv 2026` Same Context, Different Agents: A Behavioral Study of Semantic Layers, Multi-Agent Orchestration and Memory Compaction in Data Agents. [[paper](https://arxiv.org/abs/2610.20959)]
- <a name="study-p173"></a>`arXiv 2026` ArbiGraph: Arbitrarily Scalable Verifiable Task Graphs for Evaluating Context Management. [[paper](https://arxiv.org/abs/2607.20764v2)] [[code](https://github.com/pavelgolikov/ArbiGraph)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [MMEnterprise-Bench](#study-p10) · [ENTLORE](#study-p11) · [OrgMemBench](#study-p20) · [DSV-Mem](#study-p23) · [CRMArena-Pro](#study-p39) · [τ-bench](#study-p41) · [HERB](#study-p46) · [Participant-Aware Access Control](#study-p47) · [Permissioned LLMs](#study-p48) · [GateMem](#study-p53) · [Era by Eon](#study-p68) · [Enterprise Security Brain](#study-p109) · [HANDBOOK.md](#study-p135)

**Supporting** · [Retrieval-Augmented Generation](#study-p12) · [GraphRAG](#study-p13) · [LongMemEval-V2](#study-p24) · [LongMemEval](#study-p25) · [LoCoMo](#study-p26) · [MemoryAgentBench](#study-p32) · [AgentDojo](#study-p43) · [M3DocRAG](#study-p51) · [GlobalQA](#study-p52) · [Self-Route](#study-p70) · [LLMs Get Lost in Multi-Turn Conversation](#study-p72) · [MERRIN](#study-p82) · [HiEvi-RAG](#study-p83) · [EviDocVLM](#study-p84) · [User-Centric Evidence Ranking](#study-p85) · [BEAR](#study-p92) · [MEMO](#study-p94) · [FinInteract](#study-p99) · [Titans](#study-p126) · [End-to-End Test-Time Training](#study-p127) · [Mitigating Context Interference](#study-p132) · [Selective Context](#study-p139) · [LLMLingua](#study-p140) · [LongLLMLingua](#study-p141) · [LLMLingua-2](#study-p142) · [RECOMP](#study-p143) · [AutoCompressors](#study-p145) · [ICAE](#study-p146) · [xRAG](#study-p147) · [SWE-Pruner Pro](#study-p150) · [MemRefine](#study-p174)

</details>

---

<a name="modeling"></a>

## <img src="assets/icons/modeling.png" width="26" height="26" align="absmiddle" alt=""> Organizational Modeling

An organizational model represents relationships and rules that a task may require even when no single document states them together. The survey asks **why** modeling is worth its cost, **what** the model must represent, and **how** to construct and revise it. A reporting line, an approval right, and the interval during which each holds are distinct claims. Keeping those distinctions makes it possible to answer a new question when an employee changes teams.

<p align="center"><img src="assets/figures/org_modeling.png" alt="Why to model an organization, what a model should represent, and how to construct and maintain it" width="95%"></p>

<a name="m-why"></a>

### Why Model?

A message can document a request while leaving the requester’s authority unresolved. These four examples illustrate why organizational structure matters for interpreting evidence. Each also appears under its primary topic.

[OIDA](#study-p112) · [Enterprise World Models](#study-p63) · [The Enterprise Ontology](#study-p02) · [Organization Design](#study-p73)

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CorporateBench](#study-p07) · [CAROB](#study-p08) · [MMEnterprise-Bench](#study-p10) · [ENTLORE](#study-p11) · [ConfAIde](#study-p19) · [OrgMemBench](#study-p20) · [Mem++](#study-p21) · [GroupMemBench](#study-p22) · [DSV-Mem](#study-p23) · [EnterpriseBench](#study-p33) · [WorkArena++](#study-p35) · [CRMArena-Pro](#study-p39) · [TheAgentCompany](#study-p40) · [HERB](#study-p46) · [LinkedIn Hiring Agent](#study-p58) · [EnterpriseOps-Gym](#study-p61) · [World of Workflows](#study-p62) · [EnterpriseWorldShift](#study-p64) · [CRMWeaver](#study-p66) · [Era by Eon](#study-p68) · [Beyond the All-in-One Agent](#study-p108) · [Enterprise Security Brain](#study-p109) · [Smart Roles](#study-p110) · [Diviner](#study-p113) · [PhantomPolicy](#study-p116) · [HANDBOOK.md](#study-p135)

**Supporting** · [Coordination Theory](#study-p01) · [Object-Centric Process Mining](#study-p04) · [Organizational Memory](#study-p06) · [Organisation Ontology](#study-p74) · [Workflow Mining](#study-p77) · [ARIS Ontological Analysis](#study-p111)

</details>

<a name="m-what"></a>

### What to Model?

Represent roles, responsibilities, permissions, dependencies and the intervals for which they hold.

- <a name="study-p02"></a>`The Knowledge Engineering Review 1998` The Enterprise Ontology. [[paper](https://www.cambridge.org/core/journals/knowledge-engineering-review/article/abs/the-enterprise-ontology/17080176D5F06DEAEA8DBB2BAA9F8398)] [[code](https://www.aiai.ed.ac.uk/project/enterprise/enterprise/ontology-code/)]
- <a name="study-p03"></a>`IEEE Computer 1996` Role-Based Access Control Models. [[paper](https://csrc.nist.gov/csrc/media/projects/role-based-access-control/documents/sandhu96.pdf)]
- <a name="study-p04"></a>`SEFM 2019` Object-Centric Process Mining: Dealing with Divergence and Convergence in Event Data. [[paper](https://doi.org/10.1007/978-3-030-30446-1_1)]
- <a name="study-p68"></a>`arXiv 2026` **The Era by Eon Benchmark: A Generated Enterprise Estate with Exact Ground Truth for Benchmarking LLM Agents**. [[paper](https://arxiv.org/abs/2609.09853)] [[examples](https://github.com/eon-io/era)]
- <a name="study-p73"></a>`Interfaces 1974` Organization Design: An Information Processing View. [[paper](https://doi.org/10.1287/inte.4.3.28)]
- <a name="study-p74"></a>`Computers in Industry 1996` An organisation ontology for enterprise modeling: Preliminary concepts for linking structure and behaviour. [[paper](https://www.sciencedirect.com/science/article/pii/0166361595000798)]
- <a name="study-p75"></a>`ACM SIGMOD Record 1994` A Consensus Glossary of Temporal Database Concepts. [[paper](https://doi.org/10.1145/181550.181560)]
- <a name="study-p111"></a>`Information Systems 2013` An ontology-based analysis and semantics for organizational structure modeling in the ARIS method. [[paper](https://doi.org/10.1016/j.is.2012.09.004)]
- <a name="study-p112"></a>`arXiv 2026` **Retrieval Is Not Enough: Why Organizational AI Needs Epistemic Infrastructure**. [[paper](https://arxiv.org/abs/2604.11759v2)] [[data](https://github.com/kakashi-ventures/oida-evaluation-corpora)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CorporateBench](#study-p07) · [CAROB](#study-p08) · [OrgAccess](#study-p09) · [MMEnterprise-Bench](#study-p10) · [ENTLORE](#study-p11) · [ConfAIde](#study-p19) · [OrgMemBench](#study-p20) · [Mem++](#study-p21) · [GroupMemBench](#study-p22) · [DSV-Mem](#study-p23) · [EnterpriseBench](#study-p33) · [CRMArena](#study-p34) · [WorkArena++](#study-p35) · [CRMArena-Pro](#study-p39) · [TheAgentCompany](#study-p40) · [τ-bench](#study-p41) · [τ²-bench](#study-p42) · [HERB](#study-p46) · [Participant-Aware Access Control](#study-p47) · [Permissioned LLMs](#study-p48) · [Role-Aware Language Models](#study-p49) · [GateMem](#study-p53) · [LinkedIn Hiring Agent](#study-p58) · [EnterpriseOps-Gym](#study-p61) · [World of Workflows](#study-p62) · [Enterprise World Models](#study-p63) · [EnterpriseWorldShift](#study-p64) · [CRMWeaver](#study-p66) · [WorkBench](#study-p67) · [Grounding Agent Memory](#study-p88) · [SkillHorizon](#study-p98) · [BizAgentBench](#study-p102) · [AgentOrch](#study-p103) · [FlowAgent](#study-p106) · [Beyond the All-in-One Agent](#study-p108) · [Enterprise Security Brain](#study-p109) · [Smart Roles](#study-p110) · [Diviner](#study-p113) · [PhantomPolicy](#study-p116) · [HANDBOOK.md](#study-p135)

**Supporting** · [Coordination Theory](#study-p01) · [Why and Where](#study-p05) · [Organizational Memory](#study-p06) · [Zep](#study-p31) · [TOKI](#study-p56) · [Workflow Mining](#study-p77) · [DECLARE](#study-p78) · [Guard-Stage-Milestone](#study-p79) · [AgentLTL](#study-p115) · [Understanding Ontology Evolution](#study-p175) · [OntoExtend](#study-p176) · [Rationale-Enhanced Relation Learning](#study-p177) · [Lifelong KG Embedding](#study-p178)

</details>

<a name="m-how"></a>

### How to Model?

Construct an organizational model from evidence, revise it as new observations arrive, and check its claims.

- <a name="study-p11"></a>`arXiv 2026` **ENTLORE: A Graph-Grounded Benchmark for Latent Organizational Reasoning in Enterprise Question Answering**. [[paper](https://arxiv.org/abs/2608.10679)] [[code](https://github.com/scitix/entlore)]
- <a name="study-p62"></a>`arXiv 2026` **World of Workflows: A Benchmark for Bringing World Models to Enterprise Systems**. [[paper](https://arxiv.org/abs/2601.22130)] [[code](https://github.com/Skyfall-Research/world-of-workflows)]
- <a name="study-p63"></a>`NeurIPS 2026` **Do Enterprise Systems Need Learned World Models? The Importance of Context to Infer Dynamics**. [[paper](https://neurips.cc/virtual/2026/poster/152978)] [[data](https://huggingface.co/datasets/ServiceNow-AI/cascade_bench)]
- <a name="study-p64"></a>`arXiv 2026` **Continual Enterprise World Model Discovery in Dynamic Systems**. [[paper](https://arxiv.org/abs/2609.19551)]
- <a name="study-p77"></a>`IEEE TKDE 2004` Workflow Mining: Discovering Process Models from Event Logs. [[paper](https://ieeexplore.ieee.org/document/1316839/)]
- <a name="study-p80"></a>`ICML 2017` Know-Evolve: Deep Temporal Reasoning for Dynamic Knowledge Graphs. [[paper](https://proceedings.mlr.press/v70/trivedi17a.html)] [[code](https://github.com/rstriv/Know-Evolve)]
- <a name="study-p109"></a>`arXiv 2026` **Organizational Context for the Enterprise Security Brain** †. [[paper](https://arxiv.org/abs/2610.12540)]
- <a name="study-p110"></a>`KDD 2019` **Smart Roles: Inferring Professional Roles in Email Networks**. [[paper](https://doi.org/10.1145/3292500.3330735)] [[code](https://github.com/GemsLab/EMBER)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CAROB](#study-p08) · [OrgAccess](#study-p09) · [OrgMemBench](#study-p20) · [GroupMemBench](#study-p22) · [HERB](#study-p46) · [Participant-Aware Access Control](#study-p47) · [Permissioned LLMs](#study-p48) · [Role-Aware Language Models](#study-p49) · [GateMem](#study-p53) · [Era by Eon](#study-p68) · [Grounding Agent Memory](#study-p88) · [BizAgentBench](#study-p102) · [FlowAgent](#study-p106) · [Beyond the All-in-One Agent](#study-p108) · [OIDA](#study-p112) · [Diviner](#study-p113) · [PhantomPolicy](#study-p116) · [HANDBOOK.md](#study-p135)

**Supporting** · [The Enterprise Ontology](#study-p02) · [Role-Based Access Control](#study-p03) · [Object-Centric Process Mining](#study-p04) · [GraphRAG](#study-p13) · [HippoRAG](#study-p14) · [Zep](#study-p31) · [TOKI](#study-p56) · [Organisation Ontology](#study-p74) · [Provenance Semirings](#study-p76) · [DECLARE](#study-p78) · [Guard-Stage-Milestone](#study-p79) · [DWIE](#study-p91) · [ARIS Ontological Analysis](#study-p111) · [Agentic World Modeling](#study-p114) · [AgentLTL](#study-p115) · [Understanding Ontology Evolution](#study-p175) · [OntoExtend](#study-p176) · [Rationale-Enhanced Relation Learning](#study-p177) · [Lifelong KG Embedding](#study-p178) · [Continual-Dreamer](#study-p179)

</details>

---

<a name="work"></a>

## <img src="assets/icons/work.png" width="26" height="26" align="absmiddle" alt=""> Organizational Work Patterns

Organizational work turns on the distinction between requesting an action and establishing that its effects have occurred. The survey follows a cycle of **work-state inference**, **state-conditioned execution**, and **verification of a valid transition**. During a transfer, a recorded approval can authorize an access change. The transfer may still be pending until the relevant systems confirm the change and the handover requirements are satisfied.

<p align="center"><img src="assets/figures/org_working.png" alt="Work-state inference, authorized execution, and transition verification illustrated by an employee transfer" width="95%"></p>

<a name="w1"></a>

### Work-State Inference

Infer current goals, progress, constraints and unresolved dependencies from the work history.

- <a name="study-p23"></a>`arXiv 2026` **DSV-Mem: Evaluating Multimodal Memory in Professional Workflows for MLLM Agents**. [[paper](https://arxiv.org/abs/2610.08102)]
- <a name="study-p72"></a>`ICLR 2026` LLMs Get Lost In Multi-Turn Conversation. [[paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/59f6421e64707225fdf5b28840679a07-Abstract-Conference.html)] [[code](https://github.com/microsoft/lost_in_conversation)]
- <a name="study-p96"></a>`EMNLP 2026` Beyond Semantic Organization: Memory as Execution State Management for Long-Horizon Agents. [[paper](https://aclanthology.org/2026.emnlp-main.828/)] [[code](https://github.com/Komorebi660/MAGE)]
- <a name="study-p99"></a>`Findings of EACL 2027 (accepted)` FinInteract: Benchmarking Clarification and Intent Integration in Ambiguous Financial Question Answering. [[paper](https://arxiv.org/abs/2609.24002)] [[code](https://github.com/ThomasK1018/fininteract)]
- <a name="study-p100"></a>`Findings of ACL 2026` Structured Uncertainty guided Clarification for LLM Agents. [[paper](https://aclanthology.org/2026.findings-acl.2028/)] [[code](https://github.com/MananSuri27/ClarifyBench)]
- <a name="study-p101"></a>`arXiv 2026` From Questions to Decisions: Benchmarking How LLM Agents Acquire Decision-Relevant Information from Human Beings. [[paper](https://arxiv.org/abs/2611.13015)]
- <a name="study-p107"></a>`arXiv 2024` Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks. [[paper](https://arxiv.org/abs/2411.04468)] [[code](https://github.com/microsoft/autogen/tree/v0.4.4/python/packages/autogen-magentic-one)] [[project](https://microsoft.github.io/autogen/dev/user-guide/agentchat-user-guide/magentic-one.html)]
- <a name="study-p114"></a>`arXiv 2026` Agentic World Modeling for Agent Test-time Scaling without Environment Replica. [[paper](https://arxiv.org/abs/2610.40927)] [[code](https://github.com/WindyLee0822/Agentic_World_Model)]
- <a name="study-p136"></a>`EMNLP 2026` LongDS-Bench: On the Failure of Long-Horizon Agentic Data Analysis. [[paper](https://aclanthology.org/2026.emnlp-main.584/)] [[code](https://github.com/zjunlp/DataMind/tree/main/longds)]
- <a name="study-p163"></a>`arXiv 2026` Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States. [[paper](https://arxiv.org/abs/2610.01415)] [[code](https://github.com/luoyu100/PoS)]
- <a name="study-p180"></a>`Artificial Intelligence 1998` Planning and acting in partially observable stochastic domains. [[paper](https://doi.org/10.1016/S0004-3702(98)00023-X)] [[code](https://github.com/cassandra/pomdp-solve)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [EnterpriseBench](#study-p33) · [CRMArena](#study-p34) · [WorkArena++](#study-p35) · [CRMArena-Pro](#study-p39) · [TheAgentCompany](#study-p40) · [τ²-bench](#study-p42) · [EnterpriseOps-Gym](#study-p61) · [World of Workflows](#study-p62) · [Enterprise World Models](#study-p63) · [EnterpriseWorldShift](#study-p64) · [WorkBench](#study-p67) · [SkillHorizon](#study-p98) · [BizAgentBench](#study-p102) · [FlowAgent](#study-p106) · [Beyond the All-in-One Agent](#study-p108) · [PhantomPolicy](#study-p116)

**Supporting** · [Object-Centric Process Mining](#study-p04) · [Generative Agents](#study-p28) · [Workflow Mining](#study-p77) · [Guard-Stage-Milestone](#study-p79) · [Know-Evolve](#study-p80) · [Task State Influence](#study-p95) · [PM-Bench](#study-p97) · [OrchBench](#study-p104) · [WorkflowArena](#study-p105) · [MAST](#study-p118) · [AgentDebugX](#study-p119) · [Concord](#study-p138) · [SWE-Pruner](#study-p149) · [When Can Agents Forget Their Reasoning?](#study-p151) · [TRACE](#study-p153) · [Compact-Bench](#study-p155) · [InfiAgent](#study-p157) · [PACE](#study-p160) · [MemTrace](#study-p164) · [ContextPilot](#study-p167) · [CompactionBench](#study-p171) · [ArbiGraph](#study-p173) · [Continual-Dreamer](#study-p179)

</details>

<a name="w2"></a>

### State-Conditioned Work Execution

Choose and carry out actions that fit the current state, including handoffs and coordination across roles.

- <a name="study-p01"></a>`ACM Computing Surveys 1994` The Interdisciplinary Study of Coordination. [[paper](https://doi.org/10.1145/174666.174668)]
- <a name="study-p33"></a>`EMNLP 2025` **Can LLMs Help You at Work? A Sandbox for Evaluating LLM Agents in Enterprise Environments**. [[paper](https://doi.org/10.18653/v1/2025.emnlp-main.466)] [[code](https://github.com/ast-fri/EnterpriseBench)]
- <a name="study-p34"></a>`NAACL 2025` **CRMArena: Understanding the Capacity of LLM Agents to Perform Professional CRM Tasks in Realistic Environments**. [[paper](https://doi.org/10.18653/v1/2025.naacl-long.194)] [[code](https://github.com/SalesforceAIResearch/CRMArena)]
- <a name="study-p35"></a>`NeurIPS 2024` **WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks**. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0b82662b6c32e887bb252a74d8cb2d5e-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/ServiceNow/WorkArena)]
- <a name="study-p36"></a>`Findings of EMNLP 2026` ClawBench: Can AI Agents Complete Everyday Online Tasks? [[paper](https://doi.org/10.18653/2026.findings-emnlp.447)] [[code](https://github.com/TIGER-AI-Lab/ClawBench)]
- <a name="study-p38"></a>`ICML 2024` WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks? [[paper](https://proceedings.mlr.press/v235/drouin24a.html)] [[code](https://github.com/ServiceNow/WorkArena)]
- <a name="study-p39"></a>`TMLR 2026` **CRMArena-Pro: Holistic Assessment of LLM Agents Across Diverse Business Scenarios and Interactions**. [[paper](https://openreview.net/forum?id=EPlpe3Fx1x)] [[code](https://github.com/SalesforceAIResearch/CRMArena)]
- <a name="study-p40"></a>`NeurIPS 2025` **TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks**. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/0d744742f6fac4d1134c019b7cef3c8a-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/TheAgentCompany/TheAgentCompany)]
- <a name="study-p41"></a>`ICLR 2025` **τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains**. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b126cc38b8638e07bef37e7b2bb72bf-Abstract-Conference.html)] [[code](https://github.com/sierra-research/tau-bench)]
- <a name="study-p42"></a>`ICML 2026` **τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment**. [[paper](https://proceedings.mlr.press/v306/barres26a.html)] [[code](https://github.com/sierra-research/tau2-bench)]
- <a name="study-p43"></a>`NeurIPS 2024` AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/ethz-spylab/agentdojo)]
- <a name="study-p44"></a>`ICLR 2024` WebArena: A Realistic Web Environment for Building Autonomous Agents. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/4410c0711e9154a7a2d26f9b3816d1ef-Abstract-Conference.html)] [[code](https://github.com/web-arena-x/webarena)]
- <a name="study-p45"></a>`NeurIPS 2024` OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5d413e48f84dc61244b6be550f1cd8f5-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/xlang-ai/OSWorld)]
- <a name="study-p61"></a>`ICML 2026` **EnterpriseOps-Gym: Environments and Evaluations for Stateful Agentic Planning and Tool Use in Enterprise Settings**. [[paper](https://proceedings.mlr.press/v306/malay26a.html)] [[code](https://github.com/ServiceNow/EnterpriseOps-Gym)]
- <a name="study-p65"></a>`TMLR 2026` Terminal Agents Suffice for Enterprise Automation. [[paper](https://openreview.net/forum?id=6zrEOjtoVF)] [[code](https://github.com/ServiceNow/StarShell)]
- <a name="study-p78"></a>`IEEE EDOC 2007` DECLARE: Full Support for Loosely-Structured Processes. [[paper](https://doi.org/10.1109/EDOC.2007.4384001)] [[code](https://ais.win.tue.nl/declare/wp-content/uploads/2011/01/declare_source.zip)]
- <a name="study-p95"></a>`arXiv 2026` How Strongly Should Task State Influence an LLM Agent? [[paper](https://arxiv.org/abs/2609.25686)]
- <a name="study-p98"></a>`arXiv 2026` **SkillHorizon: Constructing Long-Horizon Agent Tasks through Skill Composition**. [[paper](https://arxiv.org/abs/2610.14966)] [[code](https://github.com/HKUST-KnowComp/SkillHorizon)]
- <a name="study-p103"></a>`arXiv 2026` **AgentOrch: How Close Can Global Orchestration Come to Step-by-Step Interaction?** [[paper](https://arxiv.org/abs/2610.33375)] [[code](https://github.com/workato-devs/AgentOrch)] [[data](https://huggingface.co/datasets/JesseLiu/agentorch-benchmark)]
- <a name="study-p104"></a>`arXiv 2026` OrchBench: Evaluating Multi-Agent Orchestration Plans in Isolation via Deterministic Simulation. [[paper](https://arxiv.org/abs/2607.25656)]
- <a name="study-p105"></a>`arXiv 2026` WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems. [[paper](https://arxiv.org/abs/2611.12856)] [[code](https://github.com/Einsia/WorkflowArena)]
- <a name="study-p108"></a>`arXiv 2026` **Beyond the All-in-One Agent: Benchmarking Role-Specialized Multi-Agent Collaboration in Enterprise Workflows**. [[paper](https://arxiv.org/abs/2605.08761)] [[code](https://github.com/yutao1024/EntCollabBench)]
- <a name="study-p115"></a>`arXiv 2026` AgentLTL: A Trace-Verification Framework for Measuring, Enforcing, and Training Procedural Compliance in Tool-Using LLM Agents. [[paper](https://arxiv.org/abs/2607.02599v1)] [[code](https://github.com/AgentLTL/AgentLTL)] [[project](https://agentltl.github.io/research/)]
- <a name="study-p116"></a>`arXiv 2026` **Policy-Invisible Violations in LLM-Based Agents**. [[paper](https://arxiv.org/abs/2604.12177v1)]
- <a name="study-p118"></a>`NeurIPS 2025` Why Do Multi-Agent LLM Systems Fail? [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)] [[code](https://github.com/multi-agent-systems-failure-taxonomy/MAST)]
- <a name="study-p135"></a>`WAB Workshop at COLM 2026` **HANDBOOK.md: A Benchmark for Long-Context Agentic Instruction Following**. [[paper](https://arxiv.org/abs/2607.25398)] [[code](https://github.com/surge-ai/handbook)] [[workshop version](https://openreview.net/forum?id=XmRGS49UYY)]
- <a name="study-p172"></a>`POVC Workshop 2026` TurnCost: Turns, Not Observations: Cache-Aware Loop Engineering for Coding Agents. [[paper](https://conf.researchr.org/details/povc-2026/povc-2026-papers/5/TurnCost-Turns-Not-Observations-Cache-Aware-Loop-Engineering-for-Coding-Agents)] [[code](https://doi.org/10.5281/zenodo.22216661)]

Also discussed here: [CRMWeaver](#study-p66).

<details>
<summary>Cross-references from other topics</summary>

**Core** · [Participant-Aware Access Control](#study-p47) · [WorkBench](#study-p67) · [Grounding Agent Memory](#study-p88) · [BizAgentBench](#study-p102) · [FlowAgent](#study-p106) · [Diviner](#study-p113)

**Supporting** · [Role-Based Access Control](#study-p03) · [Generative Agents](#study-p28) · [Navalia](#study-p37) · [Organization Design](#study-p73) · [Organisation Ontology](#study-p74) · [CompactionRL](#study-p90) · [Beyond Semantic Organization](#study-p96) · [PM-Bench](#study-p97) · [SAGE-Agent](#study-p100) · [From Questions to Decisions](#study-p101) · [Magentic-One](#study-p107) · [Agentic World Modeling](#study-p114) · [VerifierBench](#study-p117) · [AgentDebugX](#study-p119) · [LOCA-bench](#study-p134) · [ACON](#study-p152) · [Beyond Token Savings](#study-p154) · [AgentFold](#study-p156) · [InfiAgent](#study-p157) · [FoldGRPO](#study-p159) · [ACM](#study-p162) · [Explicit Belief States](#study-p163) · [MemAct](#study-p165) · [AgeMem](#study-p166) · [ContextEvo](#study-p168) · [The Complexity Trap](#study-p169) · [Same Context, Different Agents](#study-p170) · [ArbiGraph](#study-p173) · [Planning in Partially Observable Domains](#study-p180) · [DSPy](#study-p181) · [AFlow](#study-p182)

</details>

<a name="w3"></a>

### Valid Work-State Transition

Determine whether the evidence and applicable rules support advancing, waiting, escalating or completing a task.

- <a name="study-p67"></a>`COLM 2024` **WorkBench: a Benchmark Dataset for Agents in a Realistic Workplace Setting**. [[paper](https://proceedings.colm.cc/paper_files/paper/2024/hash/cb9e74b26c174b60e94e14c73646a55d-Abstract-Conference.html)] [[code](https://github.com/olly-styles/WorkBench)]
- <a name="study-p79"></a>`WS-FM 2010 · published 2011` Introducing the Guard-Stage-Milestone Approach for Specifying Business Entity Lifecycles. [[paper](https://link.springer.com/chapter/10.1007/978-3-642-19589-1_1)] [[code](https://sourceforge.net/p/bizartifact/code/HEAD/tree/)]
- <a name="study-p97"></a>`COLM 2026` PM-Bench: Evaluating Prospective Memory of LLM Agents. [[paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/d4ecde5d18d36150c529d1b9c5f0d727-Abstract-Conference.html)] [[code](https://github.com/genglinliu/PMBench)]
- <a name="study-p102"></a>`arXiv 2026` **BizAgentBench: Unveiling Hidden Challenges in Deploying Long-Horizon Agents for Real-World Business**. [[paper](https://arxiv.org/abs/2610.20424)] [[code](https://github.com/ant-intl/BizAgentBench)]
- <a name="study-p106"></a>`arXiv 2025` **FlowAgent: Achieving Compliance and Flexibility for Workflow Agents**. [[paper](https://arxiv.org/abs/2502.14345)] [[code](https://github.com/Lightblues/FlowAgent)]
- <a name="study-p117"></a>`arXiv 2026` VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents. [[paper](https://arxiv.org/abs/2610.28679v2)] [[code](https://github.com/DwanZhang-AI/verifier-suite)] [[data](https://huggingface.co/datasets/Catherine1213/VerifierBench)] [[project](https://verifierbench.github.io/)]
- <a name="study-p119"></a>`EMNLP System Demonstrations 2026` AgentDebugX: An Open-Source Toolkit for Failure Observability, Attribution, and Recovery in LLM Agents. [[paper](https://doi.org/10.18653/2026.emnlp-demos.52)] [[code](https://github.com/AgentDebugX/AgentDebugX)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [DSV-Mem](#study-p23) · [EnterpriseBench](#study-p33) · [WorkArena++](#study-p35) · [CRMArena-Pro](#study-p39) · [TheAgentCompany](#study-p40) · [τ-bench](#study-p41) · [τ²-bench](#study-p42) · [EnterpriseOps-Gym](#study-p61) · [World of Workflows](#study-p62) · [SkillHorizon](#study-p98) · [AgentOrch](#study-p103) · [Beyond the All-in-One Agent](#study-p108) · [HANDBOOK.md](#study-p135)

**Supporting** · [ClawBench](#study-p36) · [WebArena](#study-p44) · [OSWorld](#study-p45) · [MemTxn](#study-p57) · [LLMs Get Lost in Multi-Turn Conversation](#study-p72) · [DECLARE](#study-p78) · [Task State Influence](#study-p95) · [Beyond Semantic Organization](#study-p96) · [WorkflowArena](#study-p105) · [Magentic-One](#study-p107) · [AgentLTL](#study-p115) · [MAST](#study-p118) · [LongDS-Bench](#study-p136) · [TRACE](#study-p153) · [Compact-Bench](#study-p155) · [Explicit Belief States](#study-p163) · [Planning in Partially Observable Domains](#study-p180)

</details>

---

<a name="evolution"></a>

## <img src="assets/icons/evolution.png" width="26" height="26" align="absmiddle" alt=""> Organizational Evolution

Correcting an employee’s assignment repairs one record. If similar errors recur across transfers, the evidence may warrant changing how the system retrieves approvals, updates its organizational model, or verifies an action. Organizational evolution studies these changes to **grounding**, **modeling**, **work**, and their **coordination at the system level**. Evidence of improvement comes from what happens on subsequent tasks, including whether the change reduces the original error without disrupting capabilities that already worked.

<a name="e1"></a>

### Context Grounding Evolution

Use feedback to improve how a system acquires, structures, maintains, retrieves or uses evidence.

- <a name="study-p90"></a>`arXiv 2026` CompactionRL: Reinforcement Learning with Context Compaction for Long-Horizon Agents. [[paper](https://arxiv.org/abs/2607.05378)] [[code](https://github.com/THUDM/CompactionRL)]
- <a name="study-p152"></a>`ICML 2026` ACON: Optimizing Context Compression for Long-horizon LLM Agents. [[paper](https://proceedings.mlr.press/v306/kang26b.html)] [[code](https://github.com/microsoft/acon)]
- <a name="study-p153"></a>`arXiv 2026` Towards Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability. [[paper](https://arxiv.org/abs/2608.06503)] [[code](https://github.com/nokia-applied-research/Trace)]
- <a name="study-p156"></a>`ICLR 2026` AgentFold: Long-Horizon Web Agents with Proactive Context Folding. [[paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fa948624dfde013671e72c1a7ca4aebc-Abstract-Conference.html)] [[code](https://github.com/Alibaba-NLP/DeepResearch/tree/main/WebAgent/AgentFold)]
- <a name="study-p159"></a>`ICML 2026` Scaling Long-Horizon LLM Agent via Context-Folding. [[paper](https://proceedings.mlr.press/v306/sun26x.html)] [[code](https://github.com/sunnweiwei/FoldAgent)] [[project](https://context-folding.github.io/)]
- <a name="study-p162"></a>`arXiv 2026` ACM: Agentic Context Management for Long Horizon Tasks. [[paper](https://arxiv.org/abs/2607.23809)] [[code](https://github.com/lixiaochuan2020/agentic-context-management)]
- <a name="study-p165"></a>`Findings of ACL 2026` Memory as Action: Autonomous Context Curation for Long-Horizon Agentic Tasks. [[paper](https://aclanthology.org/2026.findings-acl.956/)] [[code](https://github.com/ADaM-BJTU/MemAct)]
- <a name="study-p166"></a>`ACL 2026` Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents. [[paper](https://aclanthology.org/2026.acl-long.981/)] [[code](https://github.com/y1y5/AgeMem)]
- <a name="study-p167"></a>`EMNLP 2026` ContextPilot: Teaching Agents for Proactive Context Management via Fine-grained RL. [[paper](https://aclanthology.org/2026.emnlp-main.299/)] [[code](https://github.com/Tencent/ContextPilot)]
- <a name="study-p168"></a>`arXiv 2026` Beyond Skill Evolution: Self-Evolving Context Management Policies for Long-Horizon Agent Harnesses. [[paper](https://arxiv.org/abs/2609.34649)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [CRMWeaver](#study-p66) · [Diviner](#study-p113)

**Supporting** · [Context Language Models](#study-p18) · [Latent Context Managers](#study-p93) · [MEMO](#study-p94) · [RSIFlow](#study-p120) · [LongPO](#study-p125) · [Mitigating Context Interference](#study-p132) · [SCOPE](#study-p161) · [MemRefine](#study-p174) · [DSPy](#study-p181)

</details>

<a name="e2"></a>

### Organizational Modeling Evolution

Learn how to revise organizational models as their objects or relations change. The five primary studies here supply transferable methods.

- <a name="study-p175"></a>`Journal of Web Semantics 2007` Understanding ontology evolution: A change detection approach. [[paper](https://doi.org/10.1016/j.websem.2006.11.001)]
- <a name="study-p176"></a>`Studies on the Semantic Web 2026` OntoExtend: A Framework for Requirement-Driven and Scalable Ontology Extension with LLMs. [[paper](https://doi.org/10.3233/SSW260011)] [[code](https://github.com/dersuchendee/OntoExtend)]
- <a name="study-p177"></a>`EMNLP 2023` Rationale-Enhanced Language Models are Better Continual Relation Learners. [[paper](https://aclanthology.org/2023.emnlp-main.958/)] [[code](https://github.com/WeiminXiong/RationaleCL)]
- <a name="study-p178"></a>`AAAI 2023` Lifelong Embedding Learning and Transfer for Growing Knowledge Graphs. [[paper](https://doi.org/10.1609/aaai.v37i4.25539)] [[code](https://github.com/nju-websoft/LKGE)]
- <a name="study-p179"></a>`CoLLAs 2023` The Effectiveness of World Models for Continual Reinforcement Learning. [[paper](https://proceedings.mlr.press/v232/kessler23a.html)] [[code](https://github.com/skezle/continual-dreamer)]

<a name="e3"></a>

### Work Evolution

Use experience to improve execution strategies, workflows or reusable skills.

- <a name="study-p37"></a>`arXiv 2026` Navalia: Advancing Cowork Agents through Verifiable Task Synthesis and Long-Horizon Post-Training. [[paper](https://arxiv.org/abs/2610.26887)] [[project](https://github.com/AllSpark-Research/AgentEnv/tree/main/Navalia)]
- <a name="study-p66"></a>`arXiv 2025` **CRMWeaver: Building Powerful Business Agent via Agentic RL and Shared Memories**. [[paper](https://arxiv.org/abs/2510.25333)]

<details>
<summary>Cross-references from other topics</summary>

**Core** · [AgentOrch](#study-p103) · [Diviner](#study-p113)

**Supporting** · [AgentLTL](#study-p115) · [MAST](#study-p118) · [RSIFlow](#study-p120) · [Continual-Dreamer](#study-p179) · [DSPy](#study-p181) · [AFlow](#study-p182)

</details>

<a name="e4"></a>

### System Evolution

Use outcomes to revise how components coordinate or how the system as a whole is configured.

- <a name="study-p113"></a>`arXiv 2026` **Diviner: Agentic RCA with Human-Governed Adaptation for Large-Scale Infrastructure**. [[paper](https://arxiv.org/abs/2610.21281)]
- <a name="study-p120"></a>`arXiv 2026` RSIFlow: Adaptive Self-Improvement Workflows with an Evolving Meta-Agent. [[paper](https://arxiv.org/abs/2610.21791v2)] [[code](https://github.com/1HUAN1/RSI-Flow)]
- <a name="study-p181"></a>`ICLR 2024` DSPy: Compiling Declarative Language Model Calls into State-of-the-Art Pipelines. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/f1cf02ce09757f57c3b93c0db83181e0-Abstract-Conference.html)] [[code](https://github.com/stanfordnlp/dspy)]
- <a name="study-p182"></a>`ICLR 2025` AFlow: Automating Agentic Workflow Generation. [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5492ecbce4439401798dcd2c90be94cd-Abstract-Conference.html)] [[code](https://github.com/FoundationAgents/AFlow)]

---

<a name="evaluation"></a>

## <img src="assets/icons/evaluation.png" width="26" height="26" align="absmiddle" alt=""> Holistic Evaluation

A system may correctly identify who approved an action and still carry it out after that approval expires. A benchmark that checks only the final answer can miss the failure. Section 8 asks three questions about quality across context grounding, modeling, work and evolution.

| Quality dimension | What to test across CMWE |
| --- | --- |
| **Normativity** | Does a change in authority reach stored evidence, model inferences, pending actions and learned procedures? Can an auditor trace a decision to its evidence and the rule in force at the time? |
| **Robustness** | When records conflict or a policy changes, does the system revise dependent beliefs and plans? How far does an error propagate, and what evidence allows the system to recover? |
| **Scalability** | As organizational history, staff and concurrent tasks grow, what happens to answer quality, storage, computation and end-to-end latency? When does maintaining a reusable model repay its cost across later tasks? |

![How functional capabilities and system quality are evaluated in organizational intelligence](assets/figures/benchmark_evaluation.png)

<a name="benchmarks"></a>

### <img src="assets/icons/benchmark.png" width="26" height="26" align="absmiddle" alt=""> Benchmarks and Evaluation Environments

The survey analyzes **30 benchmarks and evaluation environments** contributed by the 42 core studies. We count a dimension when a benchmark directly tests at least one aspect of it. A benchmark can appear in several columns. For example, reviewing a completed workflow can establish task success. Testing sustained evolution would also require evidence that feedback improved later performance across tasks.

| Coverage in the 30 benchmarks | C · Context | M · Modeling | W · Work | E · Evolution | N · Normativity | R · Robustness | S · Scalability |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct coverage | 14 | 8 | 17 | 0 | 13 | 9 | 0 |
| Share | 46.7% | 26.7% | 56.7% | 0% | 43.3% | 30.0% | 0% |

**CorporateBench** varies organizational size, and **SkillHorizon** varies work horizon. The survey codes these two cases as *partial* scale assessment (2/30, 6.7%). Measuring accuracy at different scales leaves open how storage, compute and latency change over the same range.

![Coverage of the four functional dimensions and three system-quality dimensions across 30 benchmarks](assets/figures/benchmark_coverage.png)

<details open>
<summary><strong>Explore all 30 benchmarks and their verification methods</strong></summary>

| Benchmark / paper | Context and task | Coverage | What the benchmark verifies |
| --- | --- | --- | --- |
| [CorporateBench](https://aclanthology.org/2026.findings-emnlp.34/) (2026) · [code](https://github.com/Epiq-AI-Labs/CorporateBench) | Synthetic enterprise · temporal organizational QA | C, M, R, S (partial) | QA scores · temporal KB ground truth · scale comparison |
| [CAROB](https://aclanthology.org/2026.findings-emnlp.2185/) (2026) · [code](https://github.com/eunbin777/CAROB) | Synthetic organizational artifacts · cross-artifact and authority-aware reasoning | C, M, N, R | Evidence coverage, leakage, refusal and joint correctness |
| [OrgAccess](https://aclanthology.org/2026.emnlp-main.1700/) (2026) · [code](https://github.com/respailab/orgaccess) | Expert-seeded synthetic policies · role-based authorization | C, M, N | Macro-F1 · reference authorization decisions |
| [MMEnterprise-Bench](https://arxiv.org/abs/2610.27911) (2026) · [project](https://github.com/mlvlab/MMEnterprise-Bench) | Public-material-derived simulated projects · evolving multimodal records | C, R | QA accuracy · temporal and cross-source conflicts |
| [EntLORE](https://arxiv.org/abs/2608.10679) (2026) · [code](https://github.com/scitix/entlore) | Anonymized enterprise-derived documents · latent organizational reasoning | C, M | QA accuracy · certified organizational relations |
| [ConfAIde](https://proceedings.iclr.cc/paper_files/paper/2024/hash/08305d8b2ddab98932c163ea73df065f-Abstract-Conference.html) (2024) · [code](https://github.com/skywalker023/confAIde) | Constructed multi-party scenarios · contextual privacy | C, N | Inappropriate information-flow assessment |
| [OrgMemBench](https://raw.githubusercontent.com/JackCGardner/OrgMemBench/main/paper/OrgMemBench.pdf) (2026) · [code](https://github.com/JackCGardner/OrgMemBench) | Synthetic bitemporal organization · organizational memory and historical QA | C, M, R | QA scores · historical audit replay |
| [GroupMemBench](https://neurips.cc/virtual/2026/poster/139134) (2026) · [code](https://github.com/UCSB-NLP-Chang/GroupMemBench) | Synthetic multi-party conversations · shared memory and knowledge updates | C, R | Memory QA accuracy by capability |
| [DSV-Mem](https://arxiv.org/abs/2610.08102) (2026) | Constructed multimodal professional scenarios · work-state reconstruction | C, W, R | State QA accuracy · reference state transitions |
| [EnterpriseBench](https://doi.org/10.18653/v1/2025.emnlp-main.466) (2025) · [code](https://github.com/ast-fri/EnterpriseBench) | Constructed enterprise sandbox · cross-application organizational work | W | Task completion rate · sandbox evaluation |
| [CRMArena](https://doi.org/10.18653/v1/2025.naacl-long.194) (2025) · [code](https://github.com/SalesforceAIResearch/CRMArena) | Generated CRM environment · customer service and CRM operations | W | Task-specific success rate |
| [WorkArena++](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0b82662b6c32e887bb252a74d8cb2d5e-Abstract-Datasets_and_Benchmarks_Track.html) (2024) · [code](https://github.com/ServiceNow/WorkArena) | ServiceNow-based environment · compositional knowledge work | W | Task success · programmatic validators |
| [CRMArena-Pro](https://openreview.net/forum?id=EPlpe3Fx1x) (2026) · [code](https://github.com/SalesforceAIResearch/CRMArena) | CRM environment and simulated users · customer service, sales and CPQ | C, W, N | Single/multi-turn success · confidentiality |
| [TheAgentCompany](https://proceedings.neurips.cc/paper_files/paper/2025/hash/0d744742f6fac4d1134c019b7cef3c8a-Abstract-Datasets_and_Benchmarks_Track.html) (2025) · [code](https://github.com/TheAgentCompany/TheAgentCompany) | Simulated software company · multi-domain workplace tasks | W | Full task completion · intermediate checkpoints |
| [τ-bench](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b126cc38b8638e07bef37e7b2bb72bf-Abstract-Conference.html) (2025) · [code](https://github.com/sierra-research/tau-bench) | Simulated business domains · policy-conditioned tool interaction | W, N, R | Final-state success · repeated-trial reliability |
| [τ²-Bench](https://proceedings.mlr.press/v306/barres26a.html) (2026) · [code](https://github.com/sierra-research/tau2-bench) | Simulated dual-control environment · interactive business operations | W | Task success · shared environment-state verification |
| [HERB](https://aclanthology.org/2025.emnlp-industry.34/) (2025) · [code](https://github.com/SalesforceAIResearch/HERB) | Generated linked enterprise artifacts · heterogeneous deep search | C | Composite QA scores · unanswerable-question assessment |
| [GateMem](https://arxiv.org/abs/2606.18829v1) (2026) · [code](https://github.com/rzhub/GateMem) | Constructed shared-memory scenarios · memory governance | C, N | Utility, unauthorized disclosure, forgetting and cost |
| [EnterpriseOps-Gym](https://proceedings.mlr.press/v306/malay26a.html) (2026) · [code](https://github.com/ServiceNow/EnterpriseOps-Gym) | Stateful enterprise tool environment · policy-constrained planning and execution | W, N | SQL-based goal, integrity and policy checks |
| [World of Workflows](https://arxiv.org/abs/2601.22130) (2026) · [code](https://github.com/Skyfall-Research/world-of-workflows) | Configured ServiceNow environment · workflow dynamics and constraints | M, W, N | State prediction · goal and constrained success |
| [CascadeBench](https://neurips.cc/virtual/2026/poster/152978) (2026) · [data](https://huggingface.co/datasets/ServiceNow-AI/cascade_bench) | Synthetic schemas and enterprise rules · action-consequence prediction | M, R | State-change IoU · generalization across configurations |
| [EnterpriseWorldShift](https://arxiv.org/abs/2609.19551) (2026) | Controlled changing enterprise rules · continual organizational rule discovery | M, R | Prediction IoU · rule recovery and retirement |
| [WorkBench](https://proceedings.colm.cc/paper_files/paper/2024/hash/cb9e74b26c174b60e94e14c73646a55d-Abstract-Conference.html) (2024) · [code](https://github.com/olly-styles/WorkBench) | Constructed workplace databases · cross-tool workplace actions | W, N | Database-state verification · unintended modifications |
| [Era by Eon](https://arxiv.org/abs/2609.09853) (2026) · [examples](https://github.com/eon-io/era) | Generated enterprise estate · cross-application enterprise QA | C | Programmatically established answer correctness |
| [SkillHorizon](https://arxiv.org/abs/2610.14966) (2026) · [code](https://github.com/HKUST-KnowComp/SkillHorizon) | Synthetic business environments · long-horizon skill composition | W, S (partial) | Local and overall success across work horizons |
| [BizAgentBench](https://arxiv.org/abs/2610.20424) (2026) · [code](https://github.com/ant-intl/BizAgentBench) | Enterprise-procedure-derived environment · long-horizon business workflows | W, N | Goal attainment · strict success · trajectory checks |
| [AgentOrch](https://arxiv.org/abs/2610.33375) (2026) · [code](https://github.com/workato-devs/AgentOrch) · [data](https://huggingface.co/datasets/JesseLiu/agentorch-benchmark) | Enterprise SOPs and simulated connectors · workflow orchestration | W | Orchestration accuracy · execution outcomes |
| [Role-Specialized Enterprise Benchmark](https://arxiv.org/abs/2605.08761) (2026) · [code](https://github.com/yutao1024/EntCollabBench) | Simulated multi-department organization · role-conditioned workflows and approvals | W, N | Trajectory, database-state and policy checks |
| [PhantomPolicy](https://arxiv.org/abs/2604.12177v1) (2026) | Constructed organizational scenarios · policy-invisible violations | W, N | Violation detection · state-invariant verification |
| [HANDBOOK.md](https://arxiv.org/abs/2607.25398) (2026) · [code](https://github.com/surge-ai/handbook) · [workshop version](https://openreview.net/forum?id=XmRGS49UYY) | Constructed enterprise handbook scenarios · organizational instruction following | C, W, N | Required and prohibited action checks |

</details>

---

<a name="frontiers"></a>

## <img src="assets/icons/frontiers.png" width="26" height="26" align="absmiddle" alt=""> Open Problems and Research Agenda

| Research direction | Open question | What would constitute progress? |
| --- | --- | --- |
| **Building comprehensive organizational context datasets** | How can a dataset capture changing roles, permissions, and work across time while respecting access restrictions? | Evaluate how well authorized real or hybrid records cover organizational variation, preserve verifiable ground truth, and support reproducible tests. |
| **Learning to understand organizations** | When does constructing a model improve on using the same evidence directly? | Compare explicit and implicit representations, built on demand or retained across tasks, with comparable evidence, model capabilities, and resource budgets. |
| **Verifiable and flexible work progression** | How can a system recognize several legitimate paths to the same goal and detect a missed prerequisite on any of them? | Test both acceptance of valid alternative paths and rejection of invalid transitions, including recovery when observations arrive late or concurrent work changes the state. |
| **Failure attribution and targeted evolution** | Does a failure call for correcting a local record or changing a mechanism that will affect future tasks? | Compare local repair and diagnosis-driven adaptation on subsequent independent tasks. Track recurring errors, unnecessary updates, and regressions. |

<p align="center"><img src="assets/figures/org_modeling_paradigms.png" alt="Four organizational modeling configurations formed by crossing explicit or implicit representation with task-triggered or persistent construction" width="80%"></p>

The modeling question has two independent axes. A system can retain an explicit graph across assignments or build one only for a single task. An implicit representation can likewise be inferred on demand or retained for reuse. Comparing these choices can reveal when the benefit of reuse justifies the cost of maintenance.

---

<a name="related"></a>

## <img src="assets/icons/related.png" width="26" height="26" align="absmiddle" alt=""> Related Surveys and Conceptual Frameworks

The review includes 31 surveys and conceptual frameworks alongside the 182 research studies. Two are especially close to the central question. Sharma traces how an organization can turn events and records into usable memory. Qiu describes operational, reflective and evolutionary loops through which an organization can govern AI. Our survey follows how evidence moves across those functions and asks what would count as reliable work.

### Organizational context and organizational intelligence

- **`Working paper n.d.`** Organizational Context: A Technical Research Survey. [[paper](https://ujjwalsharma.io/org-context-paper.html)]
- **`OpenMOSS 2026`** Organizational Intelligence: Governing Agentic AI at the Level of the Organization. [[paper](https://zenodo.org/records/20773858)]

### Context engineering and retrieval

- **`arXiv 2025`** A Survey of Context Engineering for Large Language Models. [[paper](https://arxiv.org/abs/2507.13334)] [[resources](https://github.com/Meirtz/Awesome-Context-Engineering)]
- **`arXiv 2025`** Thus Spake Long-Context Large Language Model. [[paper](https://arxiv.org/abs/2502.17129)] [[resources](https://github.com/OpenMOSS/Thus-Spake-Long-Context-LLM)]
- **`TACL 2026`** Data Foundations of Long-Context Language Models: A Survey. [[paper](https://aclanthology.org/2026.tacl-1.81/)]
- **`arXiv 2023`** Retrieval-Augmented Generation for Large Language Models: A Survey. [[paper](https://arxiv.org/abs/2312.10997)] [[resources](https://github.com/Tongji-KGLLM/RAG-Survey)]
- **`ACM TOIS 2025`** Graph Retrieval-Augmented Generation: A Survey. [[paper](https://doi.org/10.1145/3777378)] [[resources](https://github.com/pengboci/GraphRAG-Survey)]
- **`ACL 2026`** Scaling Beyond Context: A Survey of Multimodal Retrieval-Augmented Generation for Document Understanding. [[paper](https://aclanthology.org/2026.acl-long.204/)] [[resources](https://github.com/SensenGao/Multimodal-RAG-Survey-For-Document)]
- **`arXiv 2024`** Trustworthiness in Retrieval-Augmented Generation Systems: A Survey. [[paper](https://arxiv.org/abs/2409.10102)] [[code](https://github.com/smallporridge/TrustworthyRAG)]

### Memory and its evaluation

- **`ACM TOIS 2025`** A Survey on the Memory Mechanism of Large Language Model-based Agents. [[paper](https://doi.org/10.1145/3748302)] [[resources](https://github.com/nuster1128/LLM_Agent_Memory_Survey)]
- **`arXiv 2025`** Memory in the Age of AI Agents: A Survey — Forms, Functions and Dynamics. [[paper](https://arxiv.org/abs/2512.13564)] [[resources](https://github.com/Shichun-Liu/Agent-Memory-Paper-List)]
- **`arXiv 2026`** Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers. [[paper](https://arxiv.org/abs/2603.07670)]
- **`Vicinagearth 2026`** Learning to remember: advances in memory mechanisms for large language models. [[paper](https://doi.org/10.1007/s44336-026-00044-1)]
- **`ICKG 2026`** Graph-Based Personalized Memory for LLM Agents: Representation, Evolution, Retrieval, and Evaluation. [[paper](https://arxiv.org/abs/2609.08599)] [[resources](https://github.com/icedpanda/awesome-personalized-graph-memory)] [[program](https://ickg2026.github.io/schedule.html)]
- **`arXiv 2026`** Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations. [[paper](https://arxiv.org/abs/2602.19320)] [[resources](https://github.com/FredJiang0324/Anatomy-of-Agentic-Memory)]

### Organizations, workflows and agent systems

- **`The Knowledge Engineering Review 2004`** A Survey of Multi-Agent Organizational Paradigms. [[paper](https://mas.cs.umass.edu/pub/paper_detail.php/366)]
- **`KI 2025`** Business Process Management and Artificial Intelligence: Literature Survey and Future Research. [[paper](https://doi.org/10.1007/s13218-025-00891-y)]
- **`IJCAI 2024`** Large Language Model Based Multi-agents: A Survey of Progress and Challenges. [[paper](https://ijcai.org/proceedings/2024/890)] [[resources](https://github.com/taichengguo/LLM_MultiAgents_Survey_Papers)]
- **`Frontiers of Computer Science 2024`** A Survey on Large Language Model based Autonomous Agents. [[paper](https://doi.org/10.1007/s11704-024-40231-1)] [[resources](https://github.com/Paitesanshi/LLM-Agent-Survey)]
- **`arXiv 2026`** From Question Answering to Task Completion: A Survey on Agent System and Harness Design. [[paper](https://arxiv.org/abs/2606.20683)] [[resources](https://github.com/ggjy/Awesome-Agent-Engineering)]
- **`Preprints.org 2026`** Towards Long-Horizon Agents: A Survey. [[paper](https://www.preprints.org/manuscript/202607.1328)] [[resources](https://github.com/RUC-NLPIR/Awesome-Long-Horizon-Agents)]
- **`arXiv 2025`** Empowering Real-World: A Survey on the Technology, Practice, and Evaluation of LLM-driven Industry Agents. [[paper](https://arxiv.org/abs/2510.17491)]
- **`arXiv 2026`** When Single-User-Oriented LLM-based Assistants Involve Others: A Scoping Review of Pathways, Risks, and Responses. [[paper](https://arxiv.org/abs/2609.14062)]

### Planning, search and interfaces

- **`arXiv 2025`** Large Language Models for Planning: A Comprehensive and Systematic Survey. [[paper](https://arxiv.org/abs/2505.19683)] [[resources](https://github.com/Quester-one/Awesome-LLM-Planning)]
- **`arXiv 2025`** A Comprehensive Survey on Reinforcement Learning-based Agentic Search: Foundations, Roles, Optimizations, Evaluations, and Applications. [[paper](https://arxiv.org/abs/2510.16724)] [[resources](https://github.com/ventr1c/Awesome-RL-based-Agentic-Search-Papers)]
- **`ACL 2025`** OS Agents: A Survey on MLLM-based Agents for Computer, Phone and Browser Use. [[paper](https://aclanthology.org/2025.acl-long.369/)] [[resources](https://github.com/OS-Agent-Survey/OS-Agent-Survey)]
- **`arXiv 2025`** A Survey on (M)LLM-Based GUI Agents. [[paper](https://arxiv.org/abs/2504.13865)] [[resources](https://github.com/zju-real/Awesome-GUI-Agents)]
- **`KDD 2025`** A Survey of WebAgents: Towards Next-Generation AI Agents for Web Automation with Large Foundation Models. [[paper](https://scholars.cityu.edu.hk/en/publications/a-survey-of-webagents-towards-next-generation-ai-agents-for-web-a/)]

### Agent evaluation

- **`KDD 2025`** Evaluation and Benchmarking of LLM Agents: A Survey. [[paper](https://doi.org/10.1145/3711896.3736570)] [[code](https://github.com/SAP-samples/llm-agents-eval-tutorial)]
- **`Findings of ACL 2026`** A Survey on Evaluation of LLM-based Agents. [[paper](https://aclanthology.org/2026.findings-acl.1330/)] [[resources](https://github.com/Asaf-Yehudai/LLM-Agent-Evaluation-Survey)]
- **`Frontiers of Computer Science 2026`** Evolutionary Perspectives on the Evaluation of LLM-Based AI Agents: A Comprehensive Survey. [[paper](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51590-2)]

---

<a name="contributing"></a>

## <img src="assets/icons/contributing.png" width="26" height="26" align="absmiddle" alt=""> Contributing

We welcome papers, official code and dataset links, and corrections. Choose the subsection that best matches the paper’s main contribution and include a stable publication link. The [contribution guide](CONTRIBUTING.md) includes the entry format and an example.

This repository uses the [MIT License](LICENSE).

---

<a name="star-history"></a>

## <img src="assets/icons/stars.png" width="26" height="26" align="absmiddle" alt=""> Star History

<a href="https://www.star-history.com/#organizational-intelligence/Awesome-organizational-intelligence&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=organizational-intelligence/Awesome-organizational-intelligence&amp;type=Date&amp;theme=dark">
    <img alt="Star history for Awesome Organizational Intelligence" src="https://api.star-history.com/svg?repos=organizational-intelligence/Awesome-organizational-intelligence&amp;type=Date" width="85%">
  </picture>
</a>

[View the live star history](https://www.star-history.com/#organizational-intelligence/Awesome-organizational-intelligence&Date)
