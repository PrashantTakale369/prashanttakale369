<div align="center">

  <a href="https://www.linkedin.com/in/prashanttakale876/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://huggingface.co/AxisQuant"><img src="https://img.shields.io/badge/Hugging%20Face-Models-F3C623?style=for-the-badge&logo=huggingface&logoColor=111827" alt="Hugging Face" /></a>
  <a href="https://medium.com/@prashantcp876"><img src="https://img.shields.io/badge/Medium-Technical%20Writing-161616?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="mailto:prashantcp876@gmail.com"><img src="https://img.shields.io/badge/Email-Let's%20Talk-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

  <h3>Making large models fit. Making fast models faster.</h3>

  <p>
    <strong>Machine Learning Engineering Intern @ Glance (InMobi Group)</strong><br />
    Open-source contributor to <strong>Intel OpenVINO</strong> · Final-year B.Tech @ VIIT Pune <br />
    LLM inference · Model compression · Multimodal AI · ML systems
  </p>
  
</div>

---


### At a glance

| **27B → 24GB GPU** | **~2.97× Faster** | **#20 Globally** | **1st Place** | **500+ DSA Problems** |
|:---:|:---:|:---:|:---:|:---:|
| Published a GPTQ INT4 Qwen3.6-27B checkpoint runnable on a single 24GB GPU | Qwen3.5-4B inference speedup in the ICML'26 Efficient Qwen competition | Ranked among 550+ competition submissions | DIPEX 2025, state-level winner for SamvaadSetu | Solved 500+ DSA problems on [LeetCode](https://leetcode.com/) and GeeksforGeeks |


---

###  Technical writing

I write about the *engineering decisions* behind the numbers: what we measured, what failed, and what trade-offs made the final system work.

| Article | Where / when | Read |
|:--|:--|:--|
| **Accelerating Qwen3.5-4B Inference by Nearly 3× on a Single NVIDIA A10G GPU** | Glance Engineering · July 2026 | [Read article ↗](https://engg.glance.com/accelerating-the-qwen3-5-4b-inference-by-nearly-3x-on-a-single-nvidia-a10g-gpu-for-the-icml-2026-59fec3c7cb15) |
| **Running a 27B Model on a Single 24GB GPU: 54GB → 14GB VRAM** | Glance Engineering · July 2026 | [Read article ↗](https://engg.glance.com/running-27b-model-on-single-24gb-gpu-compressing-from-54gb-to-14gb-vram-with-near-baseline-44fad423a913) |
| **Designing a Scalable Fashion Search Engine Using Vision-Language Intelligence** | Medium · February 2026 | [Read article ↗](https://medium.com/@prashantcp876/designing-a-scalable-fashion-search-engine-using-vision-language-intelligence-3df95a6dd6be) |
| **ICML'26 Efficient Qwen Competition: Accelerating Qwen3.5-4B by 2.97×** | Medium · June 2026 | [Read article ↗](https://medium.com/@prashantcp876/icml26-efficient-qwen-competition-accelerated-2-97x-qwen3-5-4b-55443a9fbf47) |


---


### Open-source contributions

[![OpenVINO](https://img.shields.io/badge/OpenVINO-Runtime-0068B5?style=flat-square&logo=intel&logoColor=white)](https://github.com/openvinotoolkit/openvino)
[![OpenVINO GenAI](https://img.shields.io/badge/OpenVINO-GenAI-0068B5?style=flat-square&logo=intel&logoColor=white)](https://github.com/openvinotoolkit/openvino.genai)

Contributing to **Intel OpenVINO** and **OpenVINO GenAI**, with a focus on inference correctness, heterogeneous execution, speculative decoding and benchmarking.

| Contribution | Issue | Pull request | Status |
|:--|:--:|:--:|:--|
| **ARM64 : Preserve i32 arithmetic and comparison precision**<br>Address silent precision loss above 2²⁴ in CPU elementwise operations. | [#39337](https://github.com/openvinotoolkit/openvino/issues/39337) | [#39602](https://github.com/openvinotoolkit/openvino/pull/39602) | ![Approved](https://img.shields.io/badge/Review-Approved-238636?style=flat-square) |
| **GenAI : Heterogeneous LTX text-to-video inference**<br>Add a sample for heterogeneous execution of the LTX video generation model. | [#4225](https://github.com/openvinotoolkit/openvino.genai/issues/4225) | [#4238](https://github.com/openvinotoolkit/openvino.genai/pull/4238) | ![Approved](https://img.shields.io/badge/Review-Approved-238636?style=flat-square) |
| **GenAI : Speculative decoding metrics**<br>Extend `llm_bench` and WWB reporting with speculative decoding metrics. | [#3805](https://github.com/openvinotoolkit/openvino.genai/issues/3805) | [#4248](https://github.com/openvinotoolkit/openvino.genai/pull/4248) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **GenAI : SmolLM & SmolLM2 checkpoint documentation**<br>Document the checkpoints used in sample tests. | [#4705](https://github.com/openvinotoolkit/openvino.genai/issues/4705) | [#4706](https://github.com/openvinotoolkit/openvino.genai/pull/4706) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **GenAI : NaN handling in WWB accuracy validation**<br>Track an accuracy-check bug where NaN similarity incorrectly passes validation. | [#4729](https://github.com/openvinotoolkit/openvino.genai/issues/4729) | — | ![Issue tracked](https://img.shields.io/badge/Issue-Tracked-6E7681?style=flat-square) |

--- 

[![LLM4S](https://img.shields.io/badge/LLM4S-AI%20Framework-DC322F?style=flat-square&logo=scala&logoColor=white)](https://github.com/llm4s/llm4s)

Contributing to **LLM4S**, a Scala-based framework for building LLM-powered applications and AI agents, with a focus on agent execution, checkpoint recovery, LLM evaluation, safety guardrails and observability.

[![LLM4S](https://img.shields.io/badge/LLM4S-AI%20Framework-DC322F?style=flat-square&logo=scala&logoColor=white)](https://github.com/llm4s/llm4s)

Contributing to **LLM4S**, a Scala-based framework for building LLM-powered applications and AI agents, with a focus on agent execution, checkpoint recovery, LLM evaluation, safety guardrails, agent configuration and observability.

| Contribution | Issue | Pull request | Status |
|:--|:--:|:--:|:--|
| **Deep Research : Offline execution and checkpoint recovery**<br>Enable deterministic offline agent execution and validate SQLite checkpoint recovery without API credentials. | [#3660](https://github.com/llm4s/llm4s/issues/3660) | [#3739](https://github.com/llm4s/llm4s/pull/3739) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **AI Safety : LLM-as-judge guardrail**<br>Add a deterministic offline LLM safety evaluation example covering acceptance, rejection and malformed judge scores. | [#3516](https://github.com/llm4s/llm4s/issues/3516) | [#3745](https://github.com/llm4s/llm4s/pull/3745) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **Guardrails : MatchView index mapping correctness**<br>Add 13 tests covering Unicode normalization, UTF-16 boundaries and PII and secret detection span mapping. | [#3622](https://github.com/llm4s/llm4s/issues/3622) | [#3742](https://github.com/llm4s/llm4s/pull/3742) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **Agent Harness : Summarization and subagent configuration**<br>Validate summarization configuration, preservation of unrelated settings and subagent availability through regression and mutation testing. | [#3474](https://github.com/llm4s/llm4s/issues/3474) | [#3752](https://github.com/llm4s/llm4s/pull/3752) | ![Open](https://img.shields.io/badge/Open-238636?style=flat-square) |
| **Agent Harness : File tool limits and boundary validation**<br>Add 11 regression tests covering default values, configuration setters, setter chaining and lower-bound validation, verified against eight independent mutations. | [#3469](https://github.com/llm4s/llm4s/issues/3469) | [#3746](https://github.com/llm4s/llm4s/pull/3746) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |
| **Observability : Failed-span detection and regression testing**<br>Correct trace filtering examples and validate failed tool span detection through regression tests. | [#3598](https://github.com/llm4s/llm4s/issues/3598) | [#3744](https://github.com/llm4s/llm4s/pull/3744) | ![Merged](https://img.shields.io/badge/Merged-8957E5?style=flat-square) |

---

### 🏅 More milestones

- **ICML 2026 Efficient Qwen Competition:** global rank **20** from **550+ submissions** (team effort).
- **DIPEX 2025:** **1st prize**, state level, for **SamvaadSetu**.
- **Competitive programming:** solved **500+ DSA problems** across practice platforms.
- **Research-to-code mindset:** evaluate against baselines, document trade-offs, and publish reproducible implementations where possible.

