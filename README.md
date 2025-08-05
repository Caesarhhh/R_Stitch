# R-Stitch: Dynamic Trajectory Stitching for Efficient Reasoning

[![Paper](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2507.17307) 
[![Project Page](https://img.shields.io/badge/Project-Page-blue?logo=githubpages&style=flat-square)](https://caesarhhh.github.io/R-Stitch)



> 🔧 **Code is being cleaned up and will be released soon. Stay tuned!**

## 🌟 Overview

**R-Stitch** is a dynamic hybrid decoding framework that accelerates **chain-of-thought (CoT)** reasoning by intelligently switching between a **small language model (SLM)** and a **large language model (LLM)** during inference, guided by token-level confidence.

- 🚀 **Efficient latency reduction**
- 🎯 **Minimal accuracy drop**
- 🧩 **Training-free, model-agnostic, plug-and-play**
- ✅ Compatible with existing [vLLM](https://github.com/vllm-project/vllm)

<p align="center">
  <img src="assets/rstitch.png" width="600" alt="R-Stitch Diagram">
</p>

## 🧠 Motivation

While CoT prompting improves reasoning performance in LLMs, it leads to high inference latency due to long token sequences and autoregressive decoding. Prior solutions like speculative decoding suffer from low consistency and fail to utilize the strengths of smaller models.

**R-Stitch** addresses this by:
- Using the **SLM as the default generator**,
- Switching to the **LLM only when token confidence is low**.

For details, see our [paper](https://arxiv.org/abs/2507.17307).

## 📄 Citation

If you find our work useful, please consider citing:

```bibtex
@article{chen2025r,
        title={R-Stitch: Dynamic Trajectory Stitching for Efficient Reasoning},
        author={Chen, Zhuokun and Chen, Zeren and He, Jiahao and Tan, Mingkui and Cai, Jianfei and Zhuang, Bohan},
        journal={arXiv preprint arXiv:2507.17307},
        year={2025}
      }
