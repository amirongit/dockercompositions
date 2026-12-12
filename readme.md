# docker compositions

ready to go docker compose configurations; not intended to be used in production environments.

## elastic stack

[this](https://www.elastic.co/blog/getting-started-with-the-elastic-stack-and-docker-compose) guide was used; couldn't set up filebeat because there was breaking changes. [this](https://github.com/elkninja/elastic-stack-docker-part-one/issues/31) didn't work with 8.17.4.

## vllm

CPU-only vLLM serving. One service per model (`vllm-<slug>`, not `vllm`) because a vLLM process serves
one model; service names are DNS on `dockernet`, so `<slug>` must be unique.

Weights are not downloaded by the containers. The host's default HF cache
(`${HOME}/.cache/huggingface`, from the invoking shell, not from `.env`) is mounted read-only at
`/hf-cache` with `HF_HOME=/hf-cache` and `HF_HUB_OFFLINE=1`; the model is a normal hub repo id
resolved from that cache. Download on the host first:

```bash
huggingface-cli download BAAI/bge-m3   # missing from the cache = startup fails
```

Adding a model: copy the service, change the model id, `--served-model-name` (optional, defaults to
the repo id) and the host port (`4202`, `4203`, ...); no `.env` is involved.

There is no GPU image here. Two runners are in play, both in `command:`:

- chat/completion (default runner): any hub chat model, e.g. `HuggingFaceTB/SmolLM2-135M-Instruct`,
  nothing extra needed.
- pooling/embedding (what `vllm-bge-m3` uses): `--runner pooling`, plus the pooler wiring for BGE-M3,
  `--hf-overrides '{"architectures":["BgeM3EmbeddingModel"]}'` and `--pooler-config.task embed`.
  The overrides exist because the checkpoint's own architecture is not the pooling class vLLM needs;
  drop them for other embedding models unless their docs say otherwise.

Caveats, all observed on a 15 GiB box:

- `/dev/shm` must be bigger than the 64 MiB container default: the engine queue needs ~160 MiB. The
  service sets `shm_size: "1g"`; `ipc: "host"` is the heavier alternative if 1 GiB ever isn't enough.
- No `--gpu-memory-utilization` is set, so vLLM claims 90% of *node total* RAM for its KV cache and
  refuses to start when less is free, e.g. `Available memory on node 0 (6.99/15.22 GiB) ... is less
  than requested memory for kv (12.87/14.0 GiB)`. Either free RAM or add
  `--gpu-memory-utilization 0.35` to that service. It is a claim budget, not a container limit.
- CPU inference is slow and each model costs its full weights in RAM, so pin small models.
  `--enforce-eager` skips graph capture, which makes startup far quicker.
- `--max-model-len 2048`, `--max-num-seqs 16` and `--max-num-batched-tokens 2048` are deliberately
  low for CPU; raising them costs RAM, not disk.
- The cache mount is read-only, so nothing can be fetched inside the container. If `HF_HOME` is set
  differently on the host, the mount points at the wrong place.
- Harmless noise: `numa_migrate_pages/set_mempolicy: Operation not permitted` and the oneDNN → torch
  linear fallback.
