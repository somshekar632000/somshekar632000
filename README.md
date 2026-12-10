<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" alt="Somshekar M, Generative AI Engineer at BharatGen. I build foundation models end to end, and the systems that train them." width="100%"></picture>

<p>
<a href="https://somshekar632000.github.io" title="Portfolio: somshekar632000.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-dark.svg"><img src="assets/btn-portfolio-light.svg" alt="Portfolio: somshekar632000.github.io" height="46"></picture></a>
<a href="https://somshekar632000.github.io/blog/" title="Rank Zero, my blog"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-blog-dark.svg"><img src="assets/btn-blog-light.svg" alt="Rank Zero, my blog" height="46"></picture></a>
<a href="https://www.linkedin.com/in/somshekar-m" title="LinkedIn: somshekar-m"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" alt="LinkedIn: somshekar-m" height="46"></picture></a><br>
<a href="https://medium.com/@somshekarm241" title="Medium: @somshekarm241"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-medium-dark.svg"><img src="assets/btn-medium-light.svg" alt="Medium: @somshekarm241" height="46"></picture></a>
<a href="https://github.com/somshekar632000" title="GitHub: somshekar632000"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-github-dark.svg"><img src="assets/btn-github-light.svg" alt="GitHub: somshekar632000" height="46"></picture></a>
<a href="https://github.com/dcll-iiitd/Bhaskera" title="Bhaskera on GitHub"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-bhaskera-dark.svg"><img src="assets/btn-bhaskera-light.svg" alt="Bhaskera on GitHub" height="46"></picture></a>
</p>

</div>

<div align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img src="assets/divider-light.svg" alt="" width="100%"></picture></div>

## Right now

I am a **Generative AI Engineer at [BharatGen](https://bharatgen.com)**, a foundation-model initiative, working across the whole model lifecycle. My day goes from data to a served model:

<table>
<tr>
<td width="50%" valign="top"><b>Foundation models</b><br>Multi-stage training recipes: modality alignment, large-scale midtraining, instruction tuning and reasoning SFT, with hybrid thinking and non-thinking behaviour from a single model. Multimodal models that join a vision encoder to a language decoder, and multilingual models.</td>
<td width="50%" valign="top"><b>Distributed training</b><br>Multi-node training on H100 clusters: sequence packing with variable-length attention, mixed precision, activation checkpointing, throughput and memory tuning, and fault-tolerant runs with checkpoint-based resume.</td>
</tr>
<tr>
<td valign="top"><b>Data</b><br>Large-scale curation and mixing of open-source corpora, packed columnar storage for high-throughput loading, synthetic data generation with teacher models, LLM-as-judge quality filtering, and decontamination.</td>
<td valign="top"><b>Evaluation and serving</b><br>Automated benchmark suites with train/serve parity checks, pass@k analysis to guide post-training and RL, and high-throughput inference with vLLM behind OpenAI-compatible APIs.</td>
</tr>
</table>

I also work on text and image–text embedding models for retrieval and cross-modal search, and co-authored an IEEE DSAA 2026 paper on agentic LLM reasoning with LLM-as-judge evaluation.

<div align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img src="assets/divider-light.svg" alt="" width="100%"></picture></div>

## Bhaskera

<div align="center">
<a href="https://github.com/dcll-iiitd/Bhaskera"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg"><img src="assets/pipeline-light.svg" alt="Bhaskera pipeline: data, train, export, serve, with trained weights flowing back into a running vLLM engine" width="100%"></picture></a>
</div>

**[Bhaskera](https://github.com/dcll-iiitd/Bhaskera)** is an open-source framework for distributed fine-tuning of dense and Mixture-of-Experts LLMs in plain PyTorch (Apache-2.0). I architected it as a technical intern at BharatGen, and it is public at [dcll-iiitd/Bhaskera](https://github.com/dcll-iiitd/Bhaskera). Supervised fine-tuning, LoRA / QLoRA and continual pre-training run on one GPU, one node or many nodes, driven by a single YAML file.

- **No model-specific code.** Bhaskera reads a loaded model's *structure* (decoder layers, expert containers, routers, attention entry points) and enables a fast path only after verifying it numerically against the model's own forward pass. Llama, Qwen, Gemma, OLMoE and remote-code MoE models such as Param2 and Sarvam all go through the same code.
- **Fast MoE, verified.** Per-expert loops are replaced block by block with grouped GEMM, only when the inferred routing reproduces the block's own output.
- **Long context without padding.** Packed conversations train as FlashAttention varlen rows, and at startup Bhaskera checks that the gradient between packed documents is exactly zero.
- **Training and serving share the same tensors.** Export to Hugging Face format, or push trained weights straight into a running vLLM engine, the groundwork for RL fine-tuning.
- **Built on** PyTorch FSDP2 and DDP, Hugging Face `transformers` and PEFT, Ray, FlashAttention and vLLM, with no DeepSpeed or Megatron dependency.

<div align="center">
<a href="https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/BENCHMARKS.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg"><img src="assets/stats-light.svg" alt="Bhaskera in four numbers: 7.4 times faster MoE full fine-tuning, 64k tokens per GPU, 166,838 tokens per second on one node, 0 model-specific code paths" width="100%"></picture></a>
<br><br>
<a href="https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/BENCHMARKS.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/chart-moe-dark.svg"><img src="assets/chart-moe-light.svg" alt="Bar chart: full fine-tuning throughput of Qwen3-30B-A3B, Sarvam-30B and Param2-17B-A2.4B with the model's own expert loop versus Bhaskera's grouped GEMM, 13.5, 7.4 and 4.3 times faster" width="100%"></picture></a>
</div>

<sub>Median of logged runs on 8× NVIDIA H100 80 GB, from Bhaskera's own [benchmarks](https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/BENCHMARKS.md). ¹ Qwen3-30B-A3B's experts are stacked tensors in transformers 5, so its grouped path is transformers' own `grouped_mm` kernel, and the baseline is transformers' eager per-expert loop. Throughput depends on hardware and setup; these numbers describe the H100 family only.</sub>

**Validated models:** Llama-3.1-8B, Qwen3-8B, Gemma-2-9B, OLMoE-1B-7B, Qwen1.5-MoE-A2.7B, Qwen3-30B-A3B, Param2-17B-A2.4B and Sarvam-30B. Independently validated by C-DAC Pune on 4× H100 80 GB, where 16 of 16 configurations passed. Continued pretraining with a stateful Ray Data sequence packer reached 49% MFU on Qwen2.5-7B.

```bash
git clone https://github.com/dcll-iiitd/Bhaskera.git && cd Bhaskera && bash setup.sh
bhaskera-tokenize --config sft.yaml --split train      # tokenise once
bhaskera-train    --config sft.yaml --num-workers 8    # one worker per GPU; Ray starts automatically
```

[Documentation](https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/GUIDE.md) · [Benchmarks](https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/BENCHMARKS.md) · [Architecture](https://github.com/dcll-iiitd/Bhaskera/blob/main/docs/ARCHITECTURE.md) · [Changelog](https://github.com/dcll-iiitd/Bhaskera/blob/main/CHANGELOG.md)

<div align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img src="assets/divider-light.svg" alt="" width="100%"></picture></div>

## Rank Zero

<div align="center">
<a href="https://somshekar632000.github.io/blog/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/rankzero-dark.svg"><img src="assets/rankzero-light.svg" alt="Rank Zero: language models, from the basics up" width="100%"></picture></a>
</div>

Rank Zero is where I write down what I learn about language models, starting from probability and building up, one post at a time. Every figure is a narrated animation you can step through and then play with, on real data in English and Kannada. GitHub cannot run those, so this page shows only the animated pictures; the interactive versions are on the site.

**[Start with the Basics →](https://somshekar632000.github.io/blog/#basics)**

<div align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img src="assets/divider-light.svg" alt="" width="100%"></picture></div>

<div align="center">

<p><a href="https://somshekar632000.github.io"><b>Portfolio</b></a> · <a href="https://somshekar632000.github.io/blog/"><b>Rank Zero</b></a> · <a href="https://www.linkedin.com/in/somshekar-m"><b>LinkedIn</b></a> · <a href="https://medium.com/@somshekarm241"><b>Medium</b></a> · <a href="https://github.com/somshekar632000"><b>GitHub</b></a> · <a href="https://github.com/dcll-iiitd/Bhaskera"><b>Bhaskera</b></a></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/thanks-dark.svg"><img src="assets/thanks-light.svg" alt="ನಮಸ್ಕಾರ, thank you for visiting, ಧನ್ಯವಾದಗಳು" width="100%"></picture>

</div>
