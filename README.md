<div align="center">

<h1>
  <img src="docs/assets/mobileforge-logo.png" height="110" alt="MobileForge Logo"><br>
  MobileForge: Annotation-Free Adaptation for Mobile GUI Agents with Hierarchical Feedback-Guided Policy Optimization
</h1>

[![Anonymous ICLR Submission](https://img.shields.io/badge/ICLR-Anonymous_Submission-1565c0.svg)](https://mobileforge-anonymous.github.io/)
[![Project Page](https://img.shields.io/badge/🌐%20Project-Page-orange.svg)](https://mobileforge-anonymous.github.io/)
[![HuggingFace Models](https://img.shields.io/badge/🤗%20HuggingFace-Models-purple.svg)](https://huggingface.co/mobileforge-anonymous)
[![Datasets](https://img.shields.io/badge/🤗%20HuggingFace-Datasets-yellow.svg)](https://huggingface.co/mobileforge-anonymous?type=dataset)
[![Benchmark Results](https://img.shields.io/badge/🤗%20Benchmark-Results-blue.svg)](https://huggingface.co/datasets/mobileforge-anonymous/mobileforge-benchmark-results)
[![License](https://img.shields.io/badge/License-Apache_2.0-green.svg)](https://opensource.org/licenses/Apache-2.0)

<b>MobileForge turns real target-app interaction into executable curricula, hierarchical rollout feedback, and hint-contextualized policy updates without human-written tasks, demonstrations, or reward labels.</b>

</div>

## 📊 Main Results

<p align="center">
  <img src="docs/assets/main-performance.png" alt="MobileForge main benchmark performance" width="940">
</p>

MobileForge improves mobile GUI agents through annotation-free target-app adaptation. With GUI-Owl-1.5-8B, MobileForge reaches **67.24% Pass@1** and **77.59% Pass@3** on AndroidWorld, and **41.03% SR** on MobileWorld. With Qwen3-VL-8B, MobileForge raises AndroidWorld Pass@3 to **67.24%**.

## 🧩 Overview

MobileForge adapts mobile GUI agents without collecting task-specific human annotations. It combines **MobileGym** for target-app exploration and automatic curriculum generation with **HiFPO** for hint-guided rollout, hierarchical trajectory feedback, and step-level GRPO training.

### MobileGym: target-app interaction and hierarchical feedback

MobileGym grounds the adaptation loop in real target-app interaction. It explores Android apps, mines executable curriculum tasks from interaction traces, executes rollouts, and evaluates completed attempts with outcome labels, step-level process feedback, and corrective hints.

<p align="center">
  <img src="docs/assets/mobilegym.png" alt="MobileGym framework" width="760">
</p>

### HiFPO: feedback-guided policy optimization

HiFPO turns MobileGym feedback into training signals. It runs hint-guided multi-attempt rollouts, filters mastered tasks and low-quality steps, retains informative experience, and trains the agent with hint-contextualized step-level GRPO.

<p align="center">
  <img src="docs/assets/hifpo.png" alt="HiFPO optimization pipeline" width="760">
</p>

## 📁 Repository Guide

```text
MobileForge/
|-- explore/                       # Target-app exploration and MobileGym-Curriculum task generation
|-- rollout/                       # Hint-guided rollout, critic feedback, and rollout-to-GRPO processing
|-- training/                      # VERL-derived MobileForge step-level GRPO training stack
|-- evaluation/
|   |-- androidworld/              # AndroidWorld evaluation fork and reproduction utilities
|   `-- mobileworld/               # MobileWorld reproduction notes and helpers
|-- docs/                          # Models, data release, pipeline, and evaluation-result mapping
|-- metadata/                      # Public release manifests and model/result maps
`-- README.md
```

## 🚀 Where to Start

The root README is intentionally concise. Detailed setup and commands live in the component README files.

| Goal | Start here | What it covers |
| --- | --- | --- |
| Explore target apps and generate tasks | [`explore/`](explore/README.md) | Target-app exploration, APK cache, parallel exploration, and MobileGym-Curriculum task generation. |
| Run hint-guided rollouts and build GRPO data | [`rollout/`](rollout/README.md) | Multi-attempt rollout, MobileGym-Critic feedback, hint reuse, and rollout-to-training-data conversion. |
| Train with HiFPO / step-level GRPO | [`training/`](training/README.md) | Training environment, GRPO launch script, reward function, and utility tools. |
| Reproduce benchmark runs | [`evaluation/`](evaluation/) and [`docs/evaluation_results.md`](docs/evaluation_results.md) | AndroidWorld and MobileWorld artifact mapping and evaluation notes. |
| Inspect release manifests | [`docs/`](docs/) and [`metadata/`](metadata/) | Model list, dataset release notes, pipeline overview, and model-to-result mapping. |

## 📦 Release Index

| Artifact | Link | Details |
| --- | --- | --- |
| Models | [🤗 Anonymous MobileForge models](https://huggingface.co/mobileforge-anonymous) | Main ForgeQwen3 / ForgeOwl checkpoints and scaling-ablation checkpoints. See [`docs/models.md`](docs/models.md). |
| Datasets | [🤗 Anonymous MobileForge datasets](https://huggingface.co/mobileforge-anonymous?type=dataset) | Training data, exploration trajectories, and generated tasks. See [`docs/data_release.md`](docs/data_release.md). |
| Benchmark results | [🤗 `mobileforge-anonymous/mobileforge-benchmark-results`](https://huggingface.co/datasets/mobileforge-anonymous/mobileforge-benchmark-results) | AndroidWorld and MobileWorld archives. See [`docs/evaluation_results.md`](docs/evaluation_results.md). |

## 🙏 Acknowledgements

MobileForge builds on open-source resources including
[AndroidWorld](https://github.com/google-research/android_world),
[MobileWorld](https://github.com/Tongyi-MAI/MobileWorld),
[MobileAgent](https://github.com/X-PLUG/MobileAgent),
[Qwen3-VL](https://github.com/QwenLM/Qwen3-VL),
[GUI-explorer](https://github.com/iLearn-Lab/ACL25-GUI-explorer),
[VERL](https://github.com/verl-project/verl), and
[GUI-R1](https://github.com/ritzz-ai/GUI-R1).
