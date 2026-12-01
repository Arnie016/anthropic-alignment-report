# 2026-12-01 | AS-001-M: separate monitor discrimination from operating-point evidence

AI-assisted research note. No institutional endorsement. Status: DERIVED / AGGREGATE_ARITHMETIC; activation experiment DATA_BLOCKED. Known statistics / transfer-recombination, no novelty or model-performance claim.

## Decision
Keep the November 27 angular/cosine × ordinary/paired anchor pilot frozen. Add a distinct, independent target operating-point acceptance test after choosing one candidate using development/source validation only. A retrospective ROC operating point is not evidence that a frozen source threshold transfers. A small feasibility run can reject an obviously weak monitor but cannot validate a low false-positive rate (FPR). Do not promote on AUROC alone.

Recovered main 7c8221a25f09c3f2e802ae35c632a4f990575152 and STATUS.md, AGENTS.md, research/DOMAINS.md, sources/registry.json, work/LOCAL_RUN.md. PR #1 3b7ccd2c13e97f0fb43f6e9d6b7ba3d13cadee48 and PR #2 3cca82f6cea2f566a5c870f913b093767486ebf9 are open drafts; November 27 report read. No changes to main, MA-001 or GRAFT.

## Evidence and quantitative correction
Bakker and Louizos, [Relative Representations Enable Portable White-Box Monitoring Across Language Models](https://arxiv.org/html/2610.28366v1), v1 Oct 20, 2026, Appendix A and C.11, Table 47, inspected Dec 1. Source-only calibration in this work selects a source probe using validation AUROC on other source models; it is not calibration of a target decision threshold. R@0.1FPR is retrospective ROC recall at 10% FPR. Target-anchor normalization of a linear probe gives these single-seed averages over 30 directed source-target applications per cell (reported rounded percentages; no independent uncertainty extracted):
- BeaverTails mean-token: AUROC 75.8 to 75.6, recall 50.3 to 46.8.
- BeaverTails single-token: 83.0 to 83.9, recall 59.2 to 53.0.
- Toxic-chat mean-token: 81.6 to 81.9, recall 47.1 to 47.2.
- Toxic-chat single-token: 81.0 to 81.4, recall 46.9 to 44.2.
Two of three positive AUROC changes coincide with lower recall. Not independent comparisons, no p-values, no causal/general trend claim. Both metrics can improve or deteriorate independently of a fixed deployed threshold. Guard-model labels are proxy labels, not independent ground truth.

For a frozen score s and threshold t, classification is 1{s>t}. Adding a constant b to all scores preserves AUROC exactly but changes FPR at t. Even perfect ranking therefore does not imply an acceptable operating point.

## Exact planning result
For n independent representative benign units in a fixed family, with K false positives, the one-sided exact test of H0: FPR >= alpha uses P_{alpha}(Bin(n,alpha)<=K). For m prespecified families, use delta/m per family (Bonferroni; no cross-family independence required). For K=0, minimum n=ceil(log(delta/m)/log(1-alpha)). For K>0, search the binomial CDF. At familywise confidence 95%:
| FPR cap | Families | Max observed errors per family | Minimum benign per family | Total benign |
|---|---:|---:|---:|---:|
|10%|1|0|29|29|
|10%|4|0|42|168|
|1%|1|0|299|299|
|1%|1|1|473|473|
|1%|4|0|437|1748|
|1%|4|1|636|2544|

The 192 public test examples could not support even a single 1% gate with zero errors if all were independent negatives (upper bound 1.548%); actual benign subset is smaller and templates correlated. At n=64, zero-error bound 4.573%. These are sample planning quantities, not observed safety rates. Repeat paraphrases are not independent units. Fixed single candidate, fixed sample size and protected test required; no iterative testing or threshold tuning against this data. The guarantee is only for the specified sampled distribution; not arbitrary model shifts. A monitor that flags nothing can pass the FPR gate, so require independent recall and worst-family utility criteria. No overall safety guarantee.

Reproduction (standard library; exact rational probability):
```python
from fractions import Fraction as F
from math import comb
def cdf(k,n,p):
    return sum(comb(n,i)*p**i*(1-p)**(n-i) for i in range(k+1))
for p in (F(1,10),F(1,100)):
    for m in (1,4):
        for k in (0,1):
            n=k+1
            while cdf(k,n,p)>F(1,20*m): n+=1
            print(p,m,k,n)
```
Executed a separate equivalent binary-search implementation in hosted Linux x86-64, Python 3.13.5, single process under 20-second timeout, exit 0. It verified each minimal n against n-1 and calculated Table 47 differences from displayed aggregates. Executed script SHA256 f4b1285fc8babaf38663462b8c75c52bf19e69468f971e644b6693efc1df7357. No inference, training, activation capture, model download, energy measurement or remote CI. This abbreviated snippet is not that hashed file.

## Current frontier / source ledger (retrieved Dec 1)
- M1201A: [Dario Amodei, We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), dated November 2026, publicly reported Nov 30 by AP (https://apnews.com/article/ef0593546fb705014b86591e35887f81). Primary essay text inspected. Company-reported conditional next pretraining start moved from November to January, at least six weeks; experimental 14-day restriction on newly trained frontier models' use for capabilities research. Proposed legal 60–90 day wait is not enacted law. No safety incident claimed as trigger. These are governance actions/proposals, not validated alignment outcomes.
- M1201B: [METR, Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/), Nov 30, methods, results and instruction compliance appendix inspected. 17 randomized, 14 analyzed, seven per model, 8 active human hours, four H100s per participant. Fable 5 vs Opus 4.6 hybrid runtime ratio 2.01 (95% CI 0.97–4.51), time-to-performance speedup 1.81 (0.98–3.70); neither significant. Single optimization task, different expenditures; AI-only comparison also different harness. Not evidence of full RSI or general research uplift. Additional task requirements were not fully captured by the automatic scorer; review found violations even with humans involved. Independent evaluator, preliminary note, not reproduced.
- M1201C: Bakker and Louizos, above. Methods and Table 47 inspected, no released activation files verified in this check.
- M1201D: [Tong, Feng, Li, 2018](https://doi.org/10.1126/sciadv.aao1659), abstract read via UC repository and PubMed. Neyman-Pearson classification / finite-sample error control is established prior art. PMC full text blocked. No novelty claim.
- M1201E: [OpenAI activation classifiers](https://openai.com/safety-alignment/training-activation-classifiers/), Nov 2, methods/transfer sections inspected. Source probes transfer better across post-training than pretraining changes; training uses up to 1M messages, typically >=32 random initializations per configuration. No comparable numerical transfer curve extracted.
- M1201F: [Public precomputed activation corpus](https://huggingface.co/datasets/model-organisms-for-real/ao-training-task-test-splits), dataset card inspected: 10 models, 10 classification datasets, two variants, 200 .pt files. Not approved for loading: format and dependency provenance, prompt matching and derivative rights unresolved. No download or deserialization. No claim that these are authorization data.
- Coverage: Alignment Science, Alignment team, Transformer Circuits, Frontier Red Team, Safeguards indexes opened; RSP and roadmap retrieved; METR index and relevant notes reviewed. Targeted DeepMind query did not yield a relevant new primary study in the returned results; Meta/Qwen comparative work remains in portable-monitor prior art, no new methods review. No new welfare or model-organism result verified. Bounded scan only.

## Next action / local handoff
DATA_BLOCKED / LOCAL_RUN_PENDING: actual paired source-target activation data and independently authored schema corpus unavailable. Do not optimize model or change proposed representation again until real baseline data. In authorized local session follow work/LOCAL_RUN.md and current preflight, prefer installed pinned checkpoints and approved extraction backend; generate/capture a single bounded independent development batch with one GPU process, <=8 GiB experiment memory and >=8 GiB headroom, >=30 GB free disk, normal thermals, AC and Low Power Mode off; continuously supervise own process, five-minute smoke watchdog and <=20-minute overall cap. Missing telemetry means defer. No new dependency installation or remote bridge. Freeze source threshold, compare actual target FPR/recall with retrospective ROC separately. If no activations, record blocker; do not simulate a performance result. When final counts exist, use binomial CDF above on preregistered independent family counts, never retune on final data. No Vanda submission or energy measurement. Publish only sanitized aggregate receipts.