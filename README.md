<div align="center">

# Text Template Tokens are Implicit Semantic Registers in Diffusion Transformers

**Maohua Li**<sup>1,2</sup>, **Qirui Li**<sup>2,3</sup>, **Yanke Zhou**<sup>1</sup>, **Yiduo Li**<sup>2</sup>, **Zhaosheng Chi**<sup>2</sup>, **Chao Xu**<sup>2</sup>, **Cuifeng Shen**<sup>2</sup>, **Yixuan Xu**<sup>2</sup>, **Hanlin Tang**<sup>2</sup>, **Kan Liu**<sup>2</sup>, **Tao Lan**<sup>2</sup>, **Lin Qu**<sup>2</sup>, **Shao-Qun Zhang**<sup>1</sup>

<sup>1</sup>Nanjing University &emsp; <sup>2</sup>Alibaba Group &emsp; <sup>3</sup>Zhejiang University

[![ArXiv](https://img.shields.io/badge/arXiv-Paper-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.19139)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Paper-FFD21E?style=for-the-badge)](https://huggingface.co/papers/2607.19139)

</div>

<p align="center">
  <img src="assets/framework_roadmap_teaser.png" width="100%" alt="Overview of the causal interpretability framework"/>
</p>

> 🚧 Code is being organized and will be released soon. Stay tuned!

## TL;DR

Modern text-to-image diffusion transformers (e.g., Qwen-Image) condition on hidden states of an LLM/VLM encoder applied to a **chat-templated** prompt. The chat-template tokens (`<|im_end|>`, `<|im_start|>assistant`, ...) are usually treated as formatting residue. We show they are not:

- **They are dominant attention sinks.** Across models, timesteps, prompt complexity, and language, image-to-text (I2T) attention concentrates on the structural template span — e.g., `<|im_end|>` alone absorbs up to 13% of all image-query attention.
- **They carry little semantics at the encoder output.** Cross-prompt template swaps and prompt-agnostic template averaging barely change the generated object.
- **Yet they causally maintain object identity inside the DiT**, acting as *implicit semantic registers*. Prompt semantics are first injected into the image latents (within the first block), then read back into the template tokens — not transferred directly from the prompt tokens.
- **Prompt-reading heads are causally inert.** Ranking heads by image-to-semantic attention and pruning the top ones yields a **training-free** acceleration rule: removing 20% of attention FLOPs costs only 1.4 GenEval points.
- **A deeper understanding of DiTs**: our analysis reveals the internal generation mechanism inside modern large-scale DiTs across heads and depth.

## The Causal Interpretability Framework

The framework combines four complementary probes to trace where conditioning information is *read*, *routed*, and *stored* during denoising:

| Probe | Question it answers |
| --- | --- |
| **Token-level attention decomposition** | Where does I2T attention mass land over the conditioning tokens? |
| **Span-level conditioning interventions** | How much prompt-specific semantics do template tokens carry? |
| **Cross-trajectory head transplantation** | Which heads causally hold the object identity? |
| **Layer-wise causal attention masking** | Through which pathway do the registers acquire content? |

## Citation

If you find this work useful, please cite:

```bibtex
@article{li2026template,
  title   = {Text Template Tokens Are Implicit Semantic Registers in Diffusion Transformers},
  author  = {Li, Maohua and Li, Qirui and Zhou, Yanke and Li, Yiduo and Chi, Zhaosheng and Xu, Chao and Shen, Cuifeng and Xu, Yixuan and Tang, Hanlin and Liu, Kan and Lan, Tao and Qu, Lin and Zhang, Shao-Qun},
  journal = {arXiv preprint arXiv:2607.19139},
  year    = {2026}
}
```

## Acknowledgements

Our experiments are built on [DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio). We thank the authors of [Qwen-Image](https://github.com/QwenLM/Qwen-Image), FLUX.2, and Krea for open-sourcing their models.
