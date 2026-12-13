# CogitoOpus vLLM image (zstd)

A GitHub Actions job that copies `vllm/vllm-openai:<version>` to `ghcr.io/<owner>/vllm-openai-zstd:<version>` with
its layers recompressed as zstd. Nothing inside the image changes.

**Why:** a RunPod host that has never run the image downloads it in seconds but then unpacks one ~10 GB gzip layer on
a single CPU core, about 7 minutes (measured 2026-12-13 on an H100 NVL host). zstd unpacks several times faster.

## Set up (once)
1. Make a GitHub repository (for example `cogitoopus-image`) with the contents of this folder.
2. Actions tab › vllm-zstd › Run workflow (version `v0.35.0`). It takes about 20–40 minutes.
3. Your profile › Packages › `vllm-openai-zstd` › Package settings › Change visibility › Public, so RunPod can pull
   it without a login.

## New vLLM version
Run the workflow again with the new tag, then change the image in CogitoOpus (and `minCudaVersion` if the new
image needs a newer CUDA: see its `NVIDIA_REQUIRE_CUDA`).
