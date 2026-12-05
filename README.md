# de-bench upgrade-v2 parity evidence

This branch contains the single sanitized experiment archive using Git LFS.

- Adapter PR: https://github.com/harbor-framework/adapters/pull/135
- Dataset registration PR: https://github.com/harbor-framework/harbor-datasets/pull/348
- Official experiment discussion: https://huggingface.co/datasets/harborframework/parity-experiments/discussions/347

The official Hugging Face repository rejects new files because it contains 1,347,979 files, above its 1,000,000-file limit. This GitHub LFS branch is an alternate download location; official acceptance and registry publication remain with maintainers.

The archive contains three paired rounds over 62 tasks, plus sanity, oracle, cross-scoring, runtime/source provenance, and excluded/recovery attempts. Codex 0.163.0, gpt-6-astra, medium reasoning. Original passes: 42/41/40; Harbor: 41/41/41. All 186 prompt/context pair checks and 186 opposite-scorer comparisons pass.

Private reasoning and encrypted reasoning were removed, and redundant derived model transcripts and bytecode omitted. Native tool calls/results, final answers, configurations, scores and patches are retained. The internal publication-manifest.json records transformations and hashes. The original local evidence is unchanged. Token credentials are not included.

Download with Git LFS installed, then run `sha256sum -c SHA256SUMS` before extracting. The unmodified archive is 36,563,390 bytes; its SHA-256 is recorded in SHA256SUMS. See the adapter PR for experiment recovery and runtime limitations. The package metadata reflects the time of packaging; current publication links are in this README.
