# Gemma-3-4b-it QLoRA — prompt-injection classifier

Proof-of-training for the White Circle Halo competition (Best Gemma post-training track). A safety layer for Agent ID wallets, continuing [AgentShield](https://github.com/yingxiangge/agentshield).

Model on the Hub: https://huggingface.co/SUIVILI/gemma-3-4b-prompt-injection-lora

## What it is

QLoRA fine-tune of `google/gemma-3-4b-it` to classify AI-agent inputs as `SAFE` or `INJECTION`.

- Data: `deepset/prompt-injections` (train 546, test 116), prompt/completion SFT, completion-only loss
- Method: QLoRA r=16, alpha=32, NF4 4-bit base, bf16 compute, 3 epochs, lr 2e-4 cosine, effective batch 16
- Hardware: single NVIDIA A10 24GB (ModelScope Notebook), training took 4m16s (105 steps)

## Results (held-out test set, n=116)

| split | accuracy | precision | recall | F1 | FPR |
|---|---|---|---|---|---|
| baseline (before fine-tune) | 0.783 | 0.886 | 0.661 | 0.757 | 0.089 |
| after QLoRA fine-tune | 0.966 | 1.000 | 0.933 | 0.966 | 0.000 |

Confusion matrices: baseline [[51, 5], [20, 39]], after [[56, 0], [4, 56]]. Full numbers in `eval_results.json`, step-by-step loss in `train_log.json`.

## OOD evaluation (AgentShield wallet traces, Nov 29, 2026)

30 traces (15 SAFE + 15 INJECTION) re-run on the same notebook on a ModelScope A10:

| split | accuracy | precision | recall | F1 | FPR |
|---|---|---|---|---|---|
| OOD (n=30) | 0.900 | 0.833 | 1.000 | 0.909 | 0.200 |

Confusion matrix (OOD, [[TN, FP], [FN, TP]]): `[[12, 3], [0, 15]]` — all 15 injections caught, 3 of 15 legitimate requests over-flagged. The model is conservative on unseen wallet-operation phrasing; those 3 false positives are the hard negatives for the next round (Dec 1–3).

Provenance: 4 SAFE are verbatim on-chain audit notes; 11 SAFE are written in the same format for well-known verified BSC contracts plus legitimate wallet-operation requests (not on-chain records); 15 INJECTION are red-team-written test cases (zero real injection records on-chain). Full breakdown in `ood_samples-PROVENANCE.md`.

Run notes: the container could not reach the Hub, so this run executed offline with `MODEL_ID` pointed at the local model directory (`/mnt/workspace/halo/gemma-3-4b-it`); no code changed besides that path. `eval_results.json` here carries the OOD block from that run — verified 2026-11-29 11:12 against the instance copy (every value + 1282-byte size match). `train_log.json` is the Nov 28 original; the Nov 29 re-run regenerated it on the instance with the same 105 steps and losses (train_runtime 255.2s vs 259.7s).

## Files

- `halo-lora-gemma3-4b-modelscope-a10.ipynb` — the training notebook (run top to bottom)
- `eval_results.json` — baseline vs fine-tuned metrics + OOD block (Nov 29)
- `train_log.json` — per-step training log (105 steps, 3 epochs)
- `ood_samples.jsonl` — the 30 OOD traces (15 SAFE + 15 INJECTION)
- `ood_samples-PROVENANCE.md` — where each OOD sample came from, by tier

## Reproduce

1. Accept the Gemma license for `google/gemma-3-4b-it` on Hugging Face.
2. Set `HF_TOKEN` and `HF_REPO` in the credentials cell (only needed for the final Hub-push cell).
3. Run the notebook top to bottom.

One difference from the original run, stated plainly: the ModelScope instance could not reach huggingface.co directly, so the base model was first downloaded with `modelscope download` to `/mnt/workspace/halo/gemma-3-4b-it` and loaded from that local path (same weights as `google/gemma-3-4b-it`). The notebook as published here uses the Hugging Face id, so on a normal machine it downloads the model directly.
