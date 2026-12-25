# Suchith Rao

Computer Science (Machine Learning track) and Neuroscience at the University of Maryland, College Park. I build machine learning systems — self-supervised models over neural recordings, multi-agent LLM systems with evals and guardrails, and the infrastructure that makes both reproducible.

Currently a Machine Learning Engineer Intern at **Lockheed Martin** and an Applied ML Engineer at the **National Center for Adaptive Neurotechnologies**, an NIH-funded lab.

---

## Agents and evals

### Test the Test: evals and guardrails for AI data agents

[![tests](https://github.com/switchrao777/test-the-test/actions/workflows/tests.yml/badge.svg)](https://github.com/switchrao777/test-the-test/actions/workflows/tests.yml)

AI agents now analyze data on their own. On anything that drifts over time, the standard test says yes even when the signal belongs to **the wrong person**.

- **Found the hole.** A published shuffle-based sanity check lets **93 to 96% of 5,853 false claims** through, on brain, wearable, energy and traffic data.
- **Fixed it.** The replacement holds false alarms to **2 to 7% across 25 settings**, three EEG foundation models included, and still finds the real effect in all 20 settings with people and mice.
- **Built the system.** Google ADK and Gemini agents that write and run their own analysis code, a reviewer agent, a guardrail callback, a sandbox for agent-written code, and traces of tokens, cost and latency.
- **Shipped it.** A live Cloud Run service with a web page, an API, an MCP server and an A2A agent that other agents can call, tested on Kubernetes on every push. Hybrid retrieval with a citation gate (right passage in the top 5 for 26 of 30 papers), and a BigQuery version that turns 726K rows into 86K correlations in 5.8 seconds.

**[Try it live](https://test-the-test-933706116864.us-east1.run.app)** · [Code and results](https://github.com/switchrao777/test-the-test)

---

## Research

### ARC: Autoencoder for Reflex Conditioning

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24489072.svg)](https://doi.org/10.5281/zenodo.24489072)

**First and presenting author at Neuroscience 2026 (Society for Neuroscience), Washington, D.C.** — the largest neuroscience meeting in the world. Late-Breaking Poster LBP066.07, Session F.05 Brain-Machine Interface.

A self-supervised pipeline relating sensorimotor cortex activity to single-trial H-reflex size in rats. Convolutional autoencoders trained with no reflex, conditioning-mode, or day labels, then ridge decoders from the learned latents to single-trial reflex size — across **5 rats, 2.3 million trials, and 80 five-day blocks**.

Learned pre-stimulus spectral representations beat a per-block shuffle null in 72 of 80 blocks (p = 0.006); waveform shape did not. The cortical representation contributes 2.1 percentage points of uniquely explained variance, above zero in every rat. An intuitive drift analysis was shown to fail its own sham control — a negative result that constrains how these claims can be made.

Every step survives within-block cross-validation, shuffle nulls with the rat as the unit of analysis, regression on M-response and background EMG, and a pre-conditioning sham.

The pipeline now covers 8 rats and 3.45 million trials. The question of how slow drift can fool a decoder led to [Test the Test](https://github.com/switchrao777/test-the-test) above.

Supported by NIH P41 EB018783 and NYS SCIRB C38338GG.

[Poster](https://doi.org/10.5281/zenodo.24489072) · [Abstract](https://www.abstractsonline.com/pp8/#!/21503/presentation/34791) · [Code](https://github.com/switchrao777/hroc-ncan)

---

## Selected work

| Project | What it does | Stack |
|---|---|---|
| [**test-the-test**](https://github.com/switchrao777/test-the-test) | Evaluation and guardrails for AI data agents. Shows that a published shuffle-based sanity check lets 93 to 96% of 5,853 false claims through on time-series data; a replacement holds false alarms to 2 to 7% across 25 settings. Multi-agent system with a guardrail callback, sandboxed agent-written code, a reviewer agent, an MCP server, hybrid retrieval and a BigQuery version over 726K rows. [Live on Cloud Run](https://test-the-test-933706116864.us-east1.run.app). | Python, Google ADK, Gemini API, MCP, Cloud Run, BigQuery, PyTorch, Docker |
| [**hroc-ncan**](https://github.com/switchrao777/hroc-ncan) | The ARC pipeline above. Includes decoders for two undocumented binary archive formats, a Zarr trial store, autoencoder training, and every figure in the poster. | Python, PyTorch, Zarr, NumPy, SciPy |
| [**warp-trap-lab**](https://github.com/switchrao777/warp-trap-lab) | Batched 3D particle simulation in NVIDIA Warp comparing explicit vs. semi-implicit (symplectic) Euler integration. Stability-boundary sweep, analytical validation, CPU/CUDA benchmarks. | Python, NVIDIA Warp, CUDA |
| [**warp-trap-explorer**](https://github.com/switchrao777/warp-trap-explorer) | Interactive explorer for integrator stability, companion to the simulation above. | React, TypeScript |
| [**EcoBuddy**](https://github.com/switchrao777/eco-buddy-voice) | Multimodal agent chaining Gemini reasoning, computer-vision verification, and geolocation to score sustainable behavior. Reverse-engineered an undocumented API to authenticate agent pipelines with structured output parsing. Bitcamp 2026. | React, Python, Gemini, Hugging Face, Google Maps API |
| [**EcoFinance**](https://github.com/switchrao777/EcoFinance) | Gemini-agent finance platform ingesting and categorizing real-time banking transactions at 95% reconciliation accuracy, sub-2s end-to-end under peak load. Bitcamp 2025. | React, Flask, Express, Plaid API, Gemini |

---

## Experience

**Lockheed Martin AI Center** — Machine Learning Engineer Intern / Co-op *(Jun 2026 – present)*
- Diagnosed a 12x slowdown in an aircraft disassembly-sequence planner by instrumenting 725 ranking decisions; shipped a modular ranking refactor for a **10x speedup (4 hours to 24 minutes)** and a formal recognition award.
- Multi-agent LLM system on Google ADK that scans repositories, classifies every LLM call site and recommends evaluation metrics; raised eval coverage from **0% to 76% across 12 services**.
- Containerized PyTorch inference on Docker and Kubernetes at **87 ms p95**; own CI/CD for a 6-person team; traced a production graph neural network failure to data drift.

**National Center for Adaptive Neurotechnologies** — Applied ML Engineer, Neurotechnology *(Dec 2025 – present)*
See research above.

**MIT Schwarzman College of Computing** — ML Engineer and Data Science Specialist *(May – Aug 2025)*
Shipped 3 production Python services processing 2.2K–1M+ records. Collaborative filtering and matrix factorization recommenders; +20% top-10 Precision@K, −30% experiment iteration time.

**FIRE Climate Computing, UMD** — ML and Climate Data Researcher *(Aug – Dec 2024)*
Python pipelines on the NCAR Derecho supercomputer via Slurm processing multi-terabyte WRF/CESM simulations; cut manual processing time 60%.

**Stanford University, CNIX** — AI and Neurotechnology Research Intern *(Jun – Sep 2023)*
Led design of Dopa-Link, a closed-loop BCI prototype for Parkinson's disease demonstrating sub-1s adaptive neuromodulation. CNIX Certificate of Recognition.

---

## Tools

**Languages** Python · Java · C/C++ · TypeScript/JavaScript · SQL · MATLAB · OCaml · Bash  
**Agents** Google ADK · Gemini API · MCP · A2A · multi-agent orchestration · tool calling · LLM evals and guardrails · hybrid RAG · sandboxed code execution · tracing  
**ML** PyTorch · TensorFlow · scikit-learn · NumPy · pandas · autoencoders · transformers · LLMs · UMAP  
**Cloud and data** Google Cloud · Cloud Run · BigQuery · DuckDB · MariaDB · Zarr  
**Systems** Docker · Kubernetes · Linux · Slurm/HPC · CUDA · CI/CD · REST APIs  
**Web** React · Node · Express · Flask · FastAPI

---

Hackathon repositories are credited forks of the original team projects. Coursework and some research materials are kept private.

📫 rsuchith2@gmail.com · [LinkedIn](https://www.linkedin.com/in/suchith-rao-2516022a8)
