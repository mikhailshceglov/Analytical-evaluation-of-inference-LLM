# Analytical throughput predictors

## Which studies and search?
### Takeaway
Scholarly literature search (scientific-index search tool; primary articles manually opened), queries “analytical throughput prediction LLM serving GPU queueing batch KV cache 2024 2025 2026”, “LLM inference GenZ LLM-Viewer InferMax roofline GPU throughput modeling”; supplementary web searches “InferMax analytical LLM inference performance model scheduling paper github”, “GenZ generative AI inference analytical model github GenZ-LLM ASPLOS GenZ tokens per second”, “LLM-Viewer Unlocking Insights large language model inference github paper roofline”. November 30 2026 scope. Dates first posted vs updated differ.

### Cited Findings
- SLIM: OPT-1.3B/2.7B and Llama-2-7B/13B online curves report throughput in tokens/s against mean batch size (configured 1–512), including KV capacity crossing. Semi-analytical per-accelerator calibration, prefill and decode coefficients, memory-traffic saturation with active context. [Recasens, Agullo, Zhu, Wang, Torres, Berral, 2026, Fig. 1, §§VI–VIII](https://arxiv.org/html/2607.29575v1).
- Ramani and Tantawi, 2026: Poisson/Markovian arrivals, state-dependent Markov chain for occupancy, mean work per step. Three coefficients per model/accelerator from observed latencies (iteration overhead, compute per token, KV access per token). At light/moderate loads relative errors vs H100 measurements ~5% and 8% for mean ITL on Llama-3.1-8B and Qwen2.5-14B respectively; mean TTFT 14%, 16%. [Primary article](https://arxiv.org/abs/2609.20957).
- GUIDE: batch size, input/output lengths, data/tensor parallelism and GPU characteristics; analytical model analyzer extended from LLM-Viewer, task simulator with Roofline. On a single GPU mean prediction error for decode throughput aggregated across tested models is 26.80% for vLLM, 30.10% for FastGen; TTFT 9.9% and 12.3%. [Chen, Huang 2024, revised 2025, §§4–5](https://arxiv.org/html/2412.04788v2).
- GenZ: analytical prefill/decode model for architecture/workload scenario and hardware specifications, models compute, memory/network bandwidth, memory capacity, parallelism. Public source. Original 2024 paper revised 2025, title changed; developer repository describes later ECHELON extension as one batched inference step on distributed hardware. Keep versions distinct. [Bambhaniya et al., v3](https://arxiv.org/html/2406.01698v3), [repository](https://github.com/astra-sim/GenZ-LLM-Analyzer).
- LLM-Viewer is a public Roofline analyzer of operator computation and memory traffic by layer, not a full request arrival/queue simulation. [Yuan et al., 2024](https://arxiv.org/abs/2402.16363), [code](https://github.com/hahnyuan/LLM-Viewer).
- InferMax paper originally called The Effect of Scheduling and Preemption on the Efficiency of LLM Inference Serving; latest article has revised title and focus (2026). Studies cache management, preemption, upper bounds; prefer fixed edition for citation. [Kim et al. version history](https://arxiv.org/abs/2411.07447).
### Inferences
- Compare SLIM to nano-vLLM both below and above saturation, distinguish saturation in bandwidth from running out of capacity.
### Gaps
- Search is broad but does not prove completeness. Repository discovery does not establish that exact artifact version matches new publications.

## What transfers to RPS?
### Takeaway
Time to first token, decode tokens/s and requests/s are distinct. Use the target number of *completed* requests divided by wall-clock window; define lengths and concurrency.
### Cited Findings
- Authors report tokens/s, average batch size instead of requested closed-loop concurrency, and KV exhaustion marks separately. [SLIM Fig 1](https://arxiv.org/html/2607.29575v1).
### Inferences
- Fixed B at iteration level does not imply closed-loop N at client level; queueing affects elapsed time and the offered workload differs.
### Gaps
- Common held-out experiment required to rank above methods on target RPS on target mobile GPU.

## What empirical checks?
### Takeaway
Use actual steady-state RPS while closed-loop N varies. Distinguish calibration on measured steps from evaluation on held-out series.
### Cited Findings
- SLIM uses hardware-specific calibration and reports possible KV reservation savings rather than automatically reclaimed memory. [Discussion](https://arxiv.org/html/2607.29575v1).
### Inferences
- Vary batch and context separately to identify bandwidth vs capacity regimes.
### Gaps
- No verified nano-vLLM on RTX 4070 Laptop measurement found in these primary papers.
