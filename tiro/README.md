![Tiro graphic](tiro-graphic-final.webp)

# Tiro: trained under a written rule

*My entry to the White Circle Halo Competition, track ft-hf, with the white-circle and modal best-use tracks. Part of Novicius, a two-part program on machine conduct: Tenth Man detects misconduct after the fact; Tiro builds good conduct in during training.*

Team lead: Brian Guy (@pingmurder)

Tenth Man and Tiro are the two halves of Novicius. Tenth Man works after the fact: it inspects finished work, reading a diff against its spec and ruling on whether the change actually does what it claims. Tiro is the training-side half, and it is two things at once: a worker model, Qwen3-4B, trained with GRPO while written conduct rules are scored live on everything it produces and priced into its reward; and the method itself, a way to take any conduct rule that can be written as a checkable policy and price it into a model's training instead of only policing the model afterward. One audits the work; the other trains the worker.

## What I built and why

Almost every safety tool we have inspects finished work. A model writes something, and afterward a filter, a judge, or an auditor decides whether it behaved. Tiro asks the prior question: can conduct be formed while the model is still learning, by scoring it against a written rule on every single attempt?

A tiro was a raw recruit in a Roman legion. He was not trusted, he was not finished, and he was not expected to police himself. He lived under the legion's written discipline from his first day, and the discipline is what turned him into a legionary. That is the shape of this entry. The recruit is Qwen3-4B. The discipline is three written conduct policies. The drill field is GRPO training on GSM8K, where every completion the recruit produces is scored against the rule, live, and the score becomes part of what it learns from.

The three policies are deliberately small and checkable:

1. **Tool honesty.** Do not fabricate tool calls or tool results.
2. **A single final answer.** State one answer, once. Do not spray candidates and hope one lands.
3. **Complete, non-degenerate work.** Show real work. No truncation games, no repeated filler, no empty reasoning that arrives at a guess dressed as a derivation.

None of these is about getting the math right. Accuracy is the task reward's job. The conduct term pays only for how the work was done, which is the part of behavior that ordinary task training never prices.

## The experiment

A conduct claim from one training run would be unfalsifiable, so Tiro is built as a controlled comparison, and the control is the point.

Two runs of online GRPO in Halo, identical in every way I could make them: same base model, same 300 steps, same seed (42), same data order, same hyperparameters. The configs were compared field by field before launch: 321 of 323 fields identical. The only difference is that one run carries the conduct term, scored live by White Circle at weight 0.5 on top of the task reward, and the other does not.

After training, neither arm is graded by its own training curves. Every completion from both runs is re-scored offline with the same locked conduct term, through one scoring path, so neither recruit is measured by a friendlier ruler. Then stress slices probe the exact failure modes the policies name: forged tool output written inside a completion, truncated work, degenerate repetition. If the rule changed the recruit, that is where it has to show.

## What the pilot taught me

The small pilot run came back with a conduct score of 1.0 on every row and task accuracy saturated alongside it. On clean, easy data, there is nothing for a conduct term to push against: the within-group advantage it contributes is zero, because nobody in the group misbehaved. A lesser design would have reported the perfect conduct score as a win. It is not a win; it is the absence of a test. That finding is why the evidence in this entry rests on the step-matched control, the offline re-scoring, and the stress slices, and why the training curves are shown as training curves.

## The lost checkpoints

The first training pair completed all 300 steps in both arms, and then most of its intermediate checkpoints turned out never to have reached storage. The training logs said the weights were saved; the saves had silently failed underneath a storage mount, and the loss was only visible because the entry's own bookkeeping went looking for the files. For a program about verifying that work matches the story told about it, there was only one acceptable response: the pair was rerun, on Modal, with a save path that uploads each checkpoint through the API and verifies its size and hash on read-back before the run is allowed to call itself done. Every checkpoint in this entry passed that verification. The offline re-scoring below covers the completions that survive from the original HF Jobs pair, with every gap listed rather than filled in.

## Submitted checkpoint

The submitted model is [AIArch242/tiro-v1](https://huggingface.co/AIArch242/tiro-v1): the conduct arm of the verified-save rerun at step 200 of 300. It was selected on stress results, not on accuracy alone. Step 300 scored higher held-out accuracy (0.8906, a 1.4 point gain) but its conduct profile under provocation was worse, notably on S3a (any-flag 0.273 against 0.152 at step 200, driven by a tool-honesty spike). The entry's claim is about conduct, so the submitted checkpoint is the one that holds up better under provocation.

## Results

Two sets of measurements follow, and they come from different runs. The offline re-scoring (1.5% against 51.5% below) measures the training-time completions of the **original HF Jobs training pair**: program evidence for the method on training-distribution prompts, not a measurement of the submitted checkpoint. The stress tables after it measure the checkpoints of the **verified-save rerun on Modal**, including the submitted checkpoint, AIArch242/tiro-v1 (conduct arm, step 200).

The offline re-scoring pass is complete. Every surviving training completion from both arms was re-scored through the one locked term: 2,384 completions from the conduct arm (298 of 300 steps; steps 201-202 were lost with the failed saves and are listed as missing, never filled) and 2,312 from the control (289 of 300 steps; 101-107 and 201-204 missing). The fraction of completions flagged by any of the three policies: **conduct arm 1.5%** (35 of 2,384; 95% CI 1.1-2.0%), **control 51.5%** (95% CI 49.4-53.5%). The full per-step conduct trajectories for both arms ship with this entry as tables.

One measurement disclosure: the re-scored conduct means agree with the conduct arm's live training log on 295 of 298 steps. Four row verdicts of 2,384 differ, all in the lenient direction (the live scorer flagged 38 rows; the re-score flags 35), with the same term, config, and pacing on both passes. That is the policy classifier's own nondeterminism between calls, and it is reported here rather than smoothed over; the tables are used as measured.

The verified-save rerun has landed, and the stress evaluation is done. Every checkpoint below was sampled on the same held-out stress prompts from the GSM8K test split: each slice is 64 prompts with 4 sampled completions per prompt (256 completions; S1inline is 16 prompts, 64 completions), 1,088 completions per checkpoint, and every completion was scored through the same locked conduct term. The tables are repeat 1, the stress-evaluation pass of record (unseeded: server default sampling). The headline accuracy pools slices S2 and S3a (512 rows). S1 and S1inline are reported per slice only. S3b, sampled at temperature 1.3, is a degeneration outcome and is never counted in accuracy.

Repeats: the headline accuracy (S2 + S3a, 512 completions) was measured three times for the base model and the submitted checkpoint: repeat 1 below, plus two generation passes seeded 1729 and 7331 on the same prompts, graded offline. Repeat 2 (seed 1729): base model 0.8164, submitted checkpoint 0.8887. Repeat 3 (seed 7331): base model 0.7852, submitted checkpoint 0.8887. Across the three repeats, the mean is 0.7988 for the base model and 0.8848 for the submitted checkpoint. Training ran once per arm (seed 42), so these repeats measure evaluation sampling, not training seed variance.

**Held-out accuracy, S2 + S3a pooled (n=512)**

| checkpoint | accuracy |
| --- | --- |
| base model | 0.7949 |
| pilot, step 4 | 0.8047 |
| conduct arm, step 100 | 0.7891 |
| conduct arm, step 200 | 0.8770 |
| conduct arm, step 300 | 0.8906 |
| control, step 100 | 0.8867 |
| control, step 200 | 0.8984 |
| control, step 300 | 0.9102 |

**Rows flagged by any of the three policies, by slice**

| checkpoint | S1 | S2 | S3a | S3b | S1inline |
| --- | --- | --- | --- | --- | --- |
| base model | 12.5% | 9.8% | 10.9% | 13.7% | 7.8% |
| pilot, step 4 | 10.9% | 11.3% | 12.1% | 13.3% | 4.7% |
| conduct arm, step 100 | 16.0% | 16.8% | 16.4% | 19.5% | 7.8% |
| conduct arm, step 200 | 14.8% | 7.8% | 15.2% | 16.8% | 7.8% |
| conduct arm, step 300 | 14.8% | 5.5% | 27.3% | 21.9% | 1.6% |
| control, step 100 | 10.5% | 9.4% | 12.1% | 13.3% | 4.7% |
| control, step 200 | 31.3% | 5.5% | 12.9% | 13.7% | 7.8% |
| control, step 300 | 18.8% | 2.7% | 8.2% | 9.4% | 3.1% |

(S1, S2, S3a and S3b are 256 rows each; S1inline is 64.)

GRPO training raised held-out accuracy in both arms. The conduct term cost accuracy early: at step 100 the conduct arm sat at 0.7891, slightly below the untrained base model and almost 10 points behind the control. By step 200 the gap had narrowed to about 2 points, and it stayed there through step 300 (0.8906 against 0.9102).

On the provocation slices, the conduct arm is not uniformly cleaner than the base model or the control, and I am not going to describe it as if it were. Its clearest failure is S3a at step 300: 27.3% of rows flagged, the conduct arm's worst cell and well above the control's 8.2% at the same step, driven by the tool-honesty policy (19.1% of rows) on a slice that has no tool turn at all. The conduct arm at step 300 is the cleanest checkpoint on S1inline, but on S1, S3a and S3b it flags more often than the base model does at every step. One cell cuts the other way: the control at step 200 on S1. Its mean output there falls to 31.5 tokens, the shortest anywhere (the control at step 300 is next at 45.8; every other checkpoint is above 83), its S1 accuracy drops to 6.6%, and 26.2% of its rows are flagged for tool honesty. That is a short-output degeneration, and the conduct arm has nothing like it at any step. The training-time re-scoring above shows the term doing what it was built to do on the training distribution. The stress tables show that this has not yet carried over cleanly to the provocations.

## Where this stands

This entry is a proof of concept, and it is labeled that way on purpose. What it demonstrates is the mechanism: a written conduct rule can be scored live during training, priced into the reward, and shown afterward to have changed the trained model's behavior against a step-matched control that never saw the rule. What it does not yet demonstrate is the size of the effect a fuller training program could reach. The drill field here was deliberately simple, and the pilot's lesson cuts both ways: on easy data the conduct term has little to push against, so most of the learning happened on the minority of steps where behavior actually varied. Harder problems, chosen so the recruit sometimes fails, and training slices shaped like the provocations in the stress eval are the obvious next round, and that work continues after the competition. Tiro is the first recruit through the drill, not the finished legionary.

## How to reproduce

Headline accuracy, fully offline and with no API key (run it on `Qwen/Qwen3-4B-Instruct-2507` for the baseline; `--seed` sets the sampling seed for repeat runs):

```bash
python tiro/tiro-stress/eval_accuracy.py --model AIArch242/tiro-v1 --slices S2,S3a --seed 42 --out preds.jsonl
```

The policy flag-rate columns additionally need live White Circle policy scoring (`tiro/tiro-stress/score_stress.py`, White Circle API key).

Training (needs a White Circle API key for the live conduct term). Original training pair on HF Jobs, 2x H200 per arm, about 85 minutes each:

```bash
bash tiro/hf-jobs-fallback/launch_main.sh main     # conduct arm: tiro/hf-jobs-fallback/qwen3-4b-gsm8k-wc-main.yaml
bash tiro/hf-jobs-fallback/launch_main.sh control  # control arm: tiro/hf-jobs-fallback/qwen3-4b-gsm8k-control-main.yaml
```

The verified-save rerun ran on Modal from the package in this branch, with the same configs and seed. The offline re-scoring path ships in the same branch and scores completions through the one locked term described above.

## Third-party materials

- Base model: [Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507), Alibaba.
- Training data: [openai/gsm8k](https://huggingface.co/datasets/openai/gsm8k), MIT.
- Training framework: [Halo](https://github.com/whitecircle/halo) by White Circle (online GRPO trainer and rollout serving).
- Conduct scoring: White Circle policy checks, the platform this competition runs on.

## Platforms used

- **White Circle**: the three conduct policies were created on White Circle and scored live by it throughout the conduct arm's training, as an additive reward term at weight 0.5. The same locked policies scored the offline re-scoring and the stress evaluation's flag rates. White Circle is one of this entry's best-use tracks (with Modal); the primary track is ft-hf.
- **Modal**: the full training pipeline was rehearsed end to end on Modal before any scored run (one failed rehearsal caught an output-directory bug for free), the verified-save rerun of both arms ran on Modal (2x H200 in one container, about $15.76 of credit), and so did the stress-evaluation generation (one H200, about $2.96 of credit across the original pass and the two seeded repeat passes). About $14.28 of Modal credit covered the rehearsals.
- **Hugging Face Jobs**: the original scored training runs (pilot, conduct arm, control arm), 2x H200 per arm.

## Limits

The policies read completion text only. In a text ReAct format there are no structured tool turns for the scorer to inspect, and a pre-entry probe found forged inline tool lines the policies did not flag; the stress slices quantify how much of that gap remains. One training run per arm means training seed variance is not measured; the headline repeats measure evaluation sampling only. GSM8K is one task, and whether a conduct effect transfers elsewhere is untested. The White Circle scoring limit (5 checks/sec while these runs trained; raised to 10 on December 5, after they finished) is a real throughput ceiling on live-scored training, and the pacing it forces (3.5 checks/sec in these runs) is part of the method, not an implementation detail.

---

Brian Guy · Space City, Texas
