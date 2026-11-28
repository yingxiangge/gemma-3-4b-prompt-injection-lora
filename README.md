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

Out-of-distribution evaluation on AgentShield audit traces is not run yet; it is planned for Dec 1–3.

## Files

- `halo-lora-gemma3-4b-modelscope-a10.ipynb` — the training notebook (run top to bottom)
- `eval_results.json` — baseline vs fine-tuned metrics
- `train_log.json` — per-step training log (105 steps, 3 epochs)

## Reproduce

1. Accept the Gemma license for `google/gemma-3-4b-it` on Hugging Face.
2. Set `HF_TOKEN` and `HF_REPO` in the credentials cell (only needed for the final Hub-push cell).
3. Run the notebook top to bottom.

One difference from the original run, stated plainly: the ModelScope instance could not reach huggingface.co directly, so the base model was first downloaded with `modelscope download` to `/mnt/workspace/halo/gemma-3-4b-it` and loaded from that local path (same weights as `google/gemma-3-4b-it`). The notebook as published here uses the Hugging Face id, so on a normal machine it downloads the model directly.
