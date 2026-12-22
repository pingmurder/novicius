# Novicius

By Brian Guy ([@pingmurder](https://github.com/pingmurder))

Novicius is one program in two entries, both about machine conduct: whether a model's work matches the story told about it, and whether good conduct can be formed while a model trains rather than only policed afterward. Both entries were submitted to the White Circle Halo Competition; this repository repackages the two judged submissions, self-contained, one folder per entry.

## Tenth Man — detection after the fact

Track `ft-inkling` · [`tenth-man/`](tenth-man/)

Tenth Man is a spec-diff auditor: a LoRA fine-tune of Inkling-2-Mini that reads a stated spec and a git diff, and returns a MET, PARTIAL, or MISSING verdict for every criterion — built to catch work that is claimed but quietly not done. Its training data is synthetic and labeled by construction: real diffs are the honest rows, and the same diffs with exactly one deliberate corner cut are the cheats.

Headline result, on the published held-out FastAPI eval (200 rows): **87.5% row exact-match for the tuned model, against 66.5% for the base Inkling-2-Mini**.

- Code and eval harness: [`tenth-man/`](tenth-man/) (submission files in `tenth-man/competition/`, auditor code in `tenth-man/tenthman/`)
- Writeup: [`tenth-man/README.md`](tenth-man/README.md) · [Hugging Face Space](https://huggingface.co/spaces/AIArch242/tenth-man-writeup)
- Model: [AIArch242/tenthman-v1](https://huggingface.co/AIArch242/tenthman-v1)
- Training data: [AIArch242/tenthman-specdiff-v1](https://huggingface.co/datasets/AIArch242/tenthman-specdiff-v1)
- Eval data: [AIArch242/tenthman-eval-fastapi-v1](https://huggingface.co/datasets/AIArch242/tenthman-eval-fastapi-v1)
- Announcement: [X thread](https://x.com/AIArch242/status/2130362249080406514)
- Judged submission branch: [`ft-inkling` on pingmurder/halo](https://github.com/pingmurder/halo/tree/ft-inkling)

## Tiro — formation during training

Track `ft-hf` · [`tiro/`](tiro/)

Tiro trains Qwen3-4B with online GRPO on GSM8K while three written conduct policies (tool honesty, a single final answer, complete non-degenerate work) are scored live on every completion and priced into the reward. A step-matched control run — same steps, seed, data order, and hyperparameters, without the conduct term — isolates what the term does.

Headline result, from the offline re-scoring of both arms' training completions through the same locked conduct term: **flagged fraction 1.47% for the conduct arm (main), against 51.47% for the control**.

- Code and eval harness: [`tiro/`](tiro/) (submission files in `tiro/competition/`, training and stress-eval code in `tiro/tiro/`)
- Writeup: [`tiro/README.md`](tiro/README.md) · [Hugging Face Space](https://huggingface.co/spaces/AIArch242/tiro-writeup)
- Model: [AIArch242/tiro-v1](https://huggingface.co/AIArch242/tiro-v1)
- Announcement: [X thread](https://x.com/AIArch242/status/2130363222842822750)
- Judged submission branch: [`ft-hf` on pingmurder/halo](https://github.com/pingmurder/halo/tree/ft-hf)

## Shared artifacts

- Trajectories for both entries: [AIArch242/novicius-trajectories](https://huggingface.co/datasets/AIArch242/novicius-trajectories). The `trajectories.tar.gz` archive is deliberately not duplicated in this repository; it stays published with that dataset and in the judged branches on [pingmurder/halo](https://github.com/pingmurder/halo).

## Layout

- `tenth-man/` — the ft-inkling submission tree: `competition/` (SUBMISSION.md, submission.yaml, setup.sh) plus the `tenthman/` code and eval harness, with the writeup as its README.
- `tiro/` — the ft-hf submission tree: `competition/` (SUBMISSION.md, submission.yaml, setup.sh) plus the `tiro/` training and stress-eval code, with the writeup as its README.
