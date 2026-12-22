### Alexander Schlieper

MSc Computer Science (Machine Learning track) at **ETH Zurich** (graduating July 2027, GPA 5.0/6.0), based in Zurich (Swiss/EU work authorized). Previously **Google** (SRE Intern, 2026: YouTube Shopping C++ serving telemetry and a 20% project pre-training FoX-inspired forget-gated decoder-only LMs in JAX/NanoDO on 16 A100s), **Tabula (YC S24)** (Data Science Intern, Azure ML CI/CD), and **BCG X** (Visiting AI Engineer, AWS + regulated biopharma LLMs).

**Flagship & Current Research**
- [**PushBot**](https://schlieper.ch/pushbot/) ([Write-up](https://schlieper.ch/writing/2026/12/pushbot/) | [Code](https://github.com/xSurus/pushbot)): Zero-backend Unitree G1 humanoid locomotion debugger running 500 Hz MuJoCo 3.3.8 WASM and a 50 Hz ONNX Runtime Web LSTM policy (`2.38e-6` PyTorch-to-ONNX parity) in a static browser tab, with a lockstep counterfactual twin (`+36 ms` latency, `0.30x` friction, `0.60x` torque), 3D contact force X-ray, LIPM Capture Point margin, and a 16-direction push survival sweep (`27.8` to `12.5 N*s`, `-55.1%`).
- **MSc Thesis (ETH Zurich, starting Jan 2027):** Graph-based reinforcement learning and world models for erosion-safe operation and maintenance of offshore wind farms at the Chair of Structural Mechanics and Monitoring (IBK, D-BAUG), supervised by Prof. Eleni Chatzi and Lidiya Kalathiparambil Kennedy.
- **Research Project (Nov - Dec 2026): Unitree G1 World-Model RL:** Reproduced SuperMimic world-model reinforcement learning for Unitree G1 whole-body motion tracking (matching the 40-clip LAFAN1 benchmark), built hybrid simulator-state rollouts isolating compounding state drift from learned dynamics error, diagnosed stale-replay instability, and built closed-loop policy-gradient and model-trust diagnostics (`mjlab` / MuJoCo Warp).

**Open Source Contributions**
- **Merged:** [`huggingface/lerobot#5279`](https://github.com/huggingface/lerobot/pull/5279) (Nov 2026): Preserved per-episode simulator metrics in `eval_info.json` across `lerobot-eval` and in-training evaluation with unit tests (plus 7 upstream PR reviews).
- **In Review:** [`UKGovernmentBEIS/inspect_ai#6896`](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6896) (OpenAI Responses bridge logprob attribution, split multi-byte UTF-8 BPE byte alignment, sandbox proxy streaming), [`PrimeIntellect-ai/verifiers#3323`](https://github.com/PrimeIntellect-ai/verifiers/pull/3323) (fixing `parse_pytest_outcomes` false positives from captured logs), and [`mujocolab/mjlab#1386`](https://github.com/mujocolab/mjlab/pull/1386) (Draft: scale-invariant uniform mixture option for `MotionCommand._adaptive_sampling`).

**Other Repositories**
- [CIL_Monocular_depth](https://github.com/xSurus/CIL_Monocular_depth): Monocular depth estimation under distribution shift in PyTorch (DINOv2 ViT-L/14, DPT, CLIP scene audit, diffusion synthetic data, CLIP-gated SAM refinement).
- [SootAndSteel](https://github.com/xSurus/SootAndSteel): 4-player co-op game in C# / MonoGame (545 commits; 1st Audience & 3rd Jury at ETH GTC, showcased at Gamescom).

[Website](https://schlieper.ch) | [CV (PDF)](https://schlieper.ch/cv.pdf) | [LinkedIn](https://www.linkedin.com/in/alexander-schlieper) | [alexander@schlieper.ch](mailto:alexander@schlieper.ch)
