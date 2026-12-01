# Suchith Rao

Computer Science (Machine Learning track) and Neuroscience at the University of Maryland, College Park. I build machine learning systems — self-supervised models over neural recordings, multi-agent LLM tooling, and the infrastructure that makes both reproducible.

Currently an ML Engineer Intern at **Lockheed Martin** (AI Consulting) and an Applied ML Engineer at the **National Center for Adaptive Neurotechnologies**, an NIH-funded lab.

---

## Research

### ARC: Autoencoder for Reflex Conditioning

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24489072.svg)](https://doi.org/10.5281/zenodo.24489072)

**First and presenting author at Neuroscience 2026 (Society for Neuroscience), Washington, D.C.** — the largest neuroscience meeting in the world. Late-Breaking Poster LBP066.07, Session F.05 Brain-Machine Interface.

A self-supervised pipeline relating sensorimotor cortex activity to single-trial H-reflex size in rats. Convolutional autoencoders trained with no reflex, conditioning-mode, or day labels, then ridge decoders from the learned latents to single-trial reflex size — across **5 rats, 2.3 million trials, and 80 five-day blocks**.

Learned pre-stimulus spectral representations beat a per-block shuffle null in 72 of 80 blocks (p = 0.006); waveform shape did not. The cortical representation contributes 2.1 percentage points of uniquely explained variance, above zero in every rat. An intuitive drift analysis was shown to fail its own sham control — a negative result that constrains how these claims can be made.

Every step survives within-block cross-validation, shuffle nulls with the rat as the unit of analysis, regression on M-response and background EMG, and a pre-conditioning sham.

Supported by NIH P41 EB018783 and NYS SCIRB C38338GG.

[Poster](https://doi.org/10.5281/zenodo.24489072) · [Abstract](https://www.abstractsonline.com/pp8/#!/21503/presentation/34791) · [Code](https://github.com/switchrao777/hroc-ncan)

---

## Selected work

| Project | What it does | Stack |
|---|---|---|
| [**hroc-ncan**](https://github.com/switchrao777/hroc-ncan) | The ARC pipeline above. Includes decoders for two undocumented binary archive formats, a Zarr trial store, autoencoder training, and every figure in the poster. | Python, PyTorch, Zarr, NumPy, SciPy |
| [**warp-trap-lab**](https://github.com/switchrao777/warp-trap-lab) | Batched 3D particle simulation in NVIDIA Warp comparing explicit vs. semi-implicit (symplectic) Euler integration. Stability-boundary sweep, analytical validation, CPU/CUDA benchmarks. | Python, NVIDIA Warp, CUDA |
| [**warp-trap-explorer**](https://github.com/switchrao777/warp-trap-explorer) | Interactive explorer for integrator stability, companion to the simulation above. | React, TypeScript |
| [**EcoBuddy**](https://github.com/switchrao777/eco-buddy-voice) | Multimodal agent chaining Gemini reasoning, computer-vision verification, and geolocation to score sustainable behavior. Reverse-engineered an undocumented API to authenticate agent pipelines with structured output parsing. Bitcamp 2026. | React, Python, Gemini, Hugging Face, Google Maps API |
| [**EcoFinance**](https://github.com/switchrao777/EcoFinance) | Gemini-agent finance platform ingesting and categorizing real-time banking transactions at 95% reconciliation accuracy, sub-2s end-to-end under peak load. Bitcamp 2025. | React, Flask, Express, Plaid API, Gemini |

---

## Experience

**Lockheed Martin** — ML Engineer Intern *(May 2026 – present)*
Multi-agent LLM system on Google ADK that statically scans repositories, classifies every LLM call site by task type, and recommends evaluation metrics; raised eval coverage from 0% to 76% across 12 services. Containerized inference services on Kubernetes serving real-time classification of high-frequency telemetry at sub-100ms latency. Own the CI/CD pipeline for a 6-person team.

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
**ML** PyTorch · TensorFlow · scikit-learn · NumPy · pandas · autoencoders · transformers · LLMs · UMAP
**Systems** Docker · Kubernetes · Linux · Slurm/HPC · CI/CD · REST APIs · Zarr
**Web** React · Node · Express · Flask · FastAPI

---

Hackathon repositories are credited forks of the original team projects. Coursework and some research materials are kept private.

📫 rsuchith2@gmail.com · [LinkedIn](https://www.linkedin.com/in/suchith-rao-2516022a8)
