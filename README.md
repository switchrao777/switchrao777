# Suchith Rao

Computer Science (Machine Learning track) and Neuroscience at the University of Maryland, College Park. I build machine learning systems — autoencoders over neural recordings, multi-agent LLM tooling, and the infrastructure that makes both reproducible.

Currently an ML Engineer Intern at **Lockheed Martin** (AI Consulting) and an Applied ML Engineer at the **National Center for Adaptive Neurotechnologies**, an NIH-funded lab.

---

## Research

**ARC: Autoencoder for Reflex Conditioning** — first-author abstract accepted to Society for Neuroscience 2026 (poster LBP066.07).

A self-supervised pipeline relating sensorimotor cortex activity to single-trial H-reflex size in rats. Two-phase autoencoder in PyTorch (convolutional and transformer-encoder paths) over a Zarr-backed store of 23 conditioned animals, learning 48-dimensional latents that isolate cortical contribution to motor adaptation.

Getting there meant reverse-engineering an undocumented big-endian binary format from 2006-era acquisition hardware, decoding 923K trials across two EMG channels, and recovering six conditioning-phase labels spanning eighteen months of recordings. Pipeline runtime cut 35% through vectorized feature extraction.

*Rao, Senthil, Boulay, Wolpaw, Vaughan, Carp*

→ [`hroc-ncan`](https://github.com/switchrao777/hroc-ncan)

---

## Selected work

| Project | What it does | Stack |
|---|---|---|
| [**hroc-ncan**](https://github.com/switchrao777/hroc-ncan) | NIH-funded pipeline decoding rat ECoG/EMG to relate cortical activity to reflex conditioning. Binary format decoder, Zarr store, two-phase autoencoder, UMAP and variance-partition analysis. | Python, PyTorch, Zarr, NumPy, SciPy |
| [**warp-trap-lab**](https://github.com/switchrao777/warp-trap-lab) | Batched 3D particle simulation in NVIDIA Warp comparing explicit vs. semi-implicit (symplectic) Euler integration. Stability-boundary sweep, analytical validation, CPU/CUDA benchmarks. | Python, NVIDIA Warp, CUDA |
| [**warp-trap-explorer**](https://github.com/switchrao777/warp-trap-explorer) | Interactive explorer for integrator stability, built as a companion to the simulation above. | React, TypeScript |
| [**EcoBuddy**](https://github.com/switchrao777/eco-buddy-voice) | Multimodal agent chaining Gemini reasoning, computer-vision verification, and geolocation to score sustainable behavior. Reverse-engineered an undocumented API to authenticate agent pipelines with structured output parsing. **Best Use of Microsoft TerpAI, Bitcamp 2026.** | React, Python, Gemini, Hugging Face, Google Maps API |
| [**EcoFinance**](https://github.com/switchrao777/EcoFinance) | Full-stack platform ingesting and categorizing real-time banking transactions at 95% reconciliation accuracy, sub-2s end-to-end under peak load. **1st Place Overall, Bitcamp 2025** (400+ teams). | React, Flask, Express, Plaid API, Gemini |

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
