<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/alpenglow-observatory.webp">
  <img src="./assets/midnight-observatory.webp" alt="Lowmist’s observatory. An orange tabby naps on a glowing computer above a mountain lake.">
</picture>

### Hey, I’m Lowmist 👋

When a training run crashes, I want to know what the logs showed just before it failed. I built **TrainLens** to find those clues and compare the run with the ones that finished.

<a href="https://github.com/LowmistLMT/trainlens">
  <picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/trainlens-feature-compact.svg">
    <img src="./assets/trainlens-feature.svg" alt="Explore TrainLens. In the bundled SFT example, the gradient norm reached 142.7 at step 200. Loss became NaN at step 250.">
  </picture>
</a>

[Explore TrainLens](https://github.com/LowmistLMT/trainlens) · [Run the offline demo](https://github.com/LowmistLMT/trainlens#30-second-offline-quickstart)

<details>
<summary>Would you keep checkpoint 500 or 600?</summary>

For the baseline run in the demo, I’d keep **checkpoint 500**. Its validation loss was **1.12**. By step 600, training loss had fallen from 0.95 to 0.89, but validation loss had climbed to **1.15**.

</details>

### Open source contributions

I built a Unicode obfuscation scorer for Microsoft’s PyRIT. It flags invisible text, misleading changes in reading order, and lookalike letters from different scripts. It explains each score and previews any hidden text it decodes. [Merged PR #4717](https://github.com/microsoft/PyRIT/pull/4717)

In Isaac Lab, I extended quaternion SLERP to interpolate batches of rotations with a separate weight for each pair. Motion resampling now uses the shared function with normalized root quaternions when converting between frame rates. I also fixed a shortcut that skipped the starting orientation for small rotations and updated NPZ frame-rate loading for NumPy 2. [Merged PR #9414](https://github.com/isaac-sim/IsaacLab/pull/9414)

In timm, I added support for loading pretrained EfficientFormerV2 checkpoints at new fixed input sizes, including rectangular inputs like 256 × 320. The loader resamples the attention bias tables for the new grid. In CPU tests at 224 × 224, all four official model variants matched the original outputs bit for bit. [Merged PR #2922](https://github.com/huggingface/pytorch-image-models/pull/2922)

In [txtai](https://github.com/neuml/txtai/pull/1781), I changed MaxSim reranking to score up to 128 candidates at a time, so one long document only increases padding in its own batch. In a test with 2,048 synthetic candidates, the largest padded document tensor shrank from **128 MiB to 8 MiB**, with the same top five results and scores.

I built LightRAG’s [async Python client and JSON CLI](https://github.com/HKUDS/LightRAG/pull/4899) so a script can upload a document, wait for indexing, and query it. I then used the same client to build a [local MCP adapter](https://github.com/HKUDS/LightRAG/pull/4982). From Claude Desktop, you can now ask a question, follow its references, and explore related entities. The adapter offers ten read-only tools by default, with an opt-in for adding text or uploading files.

In LanceDB, I added per-worker and per-rank data-loading timings to help locate slow batches. My earlier patches let distributed training processes reuse a saved row order and check that a checkpoint matches the source table and read settings before resuming.

My other contributions include preserving t-string escapes in Black, shrinking integer pairs in Hypothesis, and handling incomplete PNG color profiles in Pillow. In GPT Researcher, I fixed streamed Markdown tables and added a 10 MiB limit to scraper responses.

<p align="center">
  <a href="https://github.com/microsoft/PyRIT/pull/4717"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-pyrit.svg" width="400">
    <img src="./assets/contribution-pyrit.svg" width="32.5%" alt="PyRIT merged pull request 4717. Score Unicode obfuscation and preview decoded hidden text.">
  </picture></a>
  <a href="https://github.com/isaac-sim/IsaacLab/pull/9414"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-isaaclab.svg" width="400">
    <img src="./assets/contribution-isaaclab.svg" width="32.5%" alt="Isaac Lab merged pull request 9414. Interpolate quaternion pairs in batches and fix rotation errors when resampling motion.">
  </picture></a>
  <a href="https://github.com/huggingface/pytorch-image-models/pull/2922"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-timm.svg" width="400">
    <img src="./assets/contribution-timm.svg" width="32.5%" alt="timm merged pull request 2922. Load pretrained EfficientFormerV2 checkpoints at new fixed image sizes, including rectangular inputs.">
  </picture></a>
  <a href="https://github.com/neuml/txtai/pull/1781"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-txtai.svg" width="400">
    <img src="./assets/contribution-txtai.svg" width="32.5%" alt="txtai merged pull request 1781. Score multi-vector candidates in batches to reduce padding while preserving the final ranking.">
  </picture></a>
  <a href="https://github.com/HKUDS/LightRAG/pull/4982"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-lightrag-mcp.svg" width="400">
    <img src="./assets/contribution-lightrag-mcp.svg" width="32.5%" alt="LightRAG merged pull request 4982. Query a running server and explore its knowledge graph from an MCP host. Ten read-only tools are available by default.">
  </picture></a>
  <a href="https://github.com/HKUDS/LightRAG/pull/4899"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-lightrag.svg" width="400">
    <img src="./assets/contribution-lightrag.svg" width="32.5%" alt="LightRAG merged pull request 4899. Use an async Python REST client or a JSON command-line tool to upload documents and query a running server.">
  </picture></a>
  <a href="https://github.com/lancedb/lancedb/pull/5455"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-lancedb-latency.svg" width="400">
    <img src="./assets/contribution-lancedb-latency.svg" width="32.5%" alt="LanceDB merged pull request 5455. Compare batch wait times across training ranks and inspect data-loading latency by worker.">
  </picture></a>
  <a href="https://github.com/lancedb/lancedb/pull/5451"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-lancedb-checkpoints.svg" width="400">
    <img src="./assets/contribution-lancedb-checkpoints.svg" width="32.5%" alt="LanceDB merged pull request 5451. Validate the source table and read order before restoring a data-loading checkpoint.">
  </picture></a>
  <a href="https://github.com/lancedb/lancedb/pull/5426"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-lancedb.svg" width="400">
    <img src="./assets/contribution-lancedb.svg" width="32.5%" alt="LanceDB merged pull request 5426. Reuse a saved row order across distributed training processes.">
  </picture></a>
  <a href="https://github.com/psf/black/pull/5756"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-black.svg" width="400">
    <img src="./assets/contribution-black.svg" width="32.5%" alt="Black merged pull request 5756. Preserve Unicode escape spellings inside Python t-string interpolation expressions.">
  </picture></a>
  <a href="https://github.com/HypothesisWorks/hypothesis/pull/4986"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-hypothesis.svg" width="400">
    <img src="./assets/contribution-hypothesis.svg" width="32.5%" alt="Hypothesis merged pull request 4986. Shrink integer pairs toward a nonzero target while preserving their difference.">
  </picture></a>
  <a href="https://github.com/assafelovic/gpt-researcher/pull/2376"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-gpt-researcher-scraper.svg" width="400">
    <img src="./assets/contribution-gpt-researcher-scraper.svg" width="32.5%" alt="GPT Researcher merged pull request 2376. Enforce a 10 MiB limit while reading web responses.">
  </picture></a>
  <a href="https://github.com/python-pillow/Pillow/pull/10646"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-pillow.svg" width="400">
    <img src="./assets/contribution-pillow.svg" width="32.5%" alt="Pillow merged pull request 10646. Handle incomplete PNG color profiles consistently.">
  </picture></a>
  <a href="https://github.com/assafelovic/gpt-researcher/pull/2325"><picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/LowmistLMT/LowmistLMT/main/assets/contribution-gpt-researcher.svg" width="400">
    <img src="./assets/contribution-gpt-researcher.svg" width="32.5%" alt="GPT Researcher merged pull request 2325. Keep Markdown tables intact in streamed reports.">
  </picture></a>
</p>
