# Posterior EEG in the 250 ms after the cue marker predicts the cued side in 24 unseen people

Does a motor-imagery benchmark contain transferable information about the instructed hand immediately after the instruction appears? In EEGMMIDB, a target appears on the same side of the screen as the fist the participant is asked to imagine moving. This design motivates an early cue-aligned baseline. Trocellier et al. found that including cue onset changed deep-model accuracy on two other imagery datasets. We ask how much label information a simple short-window model can recover in EEGMMIDB. [Trocellier et al. (2026)](https://doi.org/10.3389/fnrgo.2026.1804143)

## Methods

We locked the split, features, classifier, and decision rule before measuring accuracy. We excluded all eight participants named in the earlier SciScape analysis. A deterministic hash assigned 24 people to development and 24 to confirmation. We used only the left-versus-right imagery runs (04, 08 and 12). All 144 source files passed official checksum verification. All three recordings from development participant S088 had a different sampling rate. They were excluded by the fixed 160 Hz rule, leaving 23 development participants (1,035 trials) and 24 confirmation participants (1,080 trials). All 45 trials per included participant stayed within the recording boundaries.

We fit three independent logistic regression classifiers on development people. The first used mean voltages from eight posterior scalp channels in five 50 ms bins immediately following the cue. The second used the same channels and calculation 500 ms earlier. The third used 8–13 Hz and 14–30 Hz power from seven central scalp channels 0.75–2.0 s after the cue. Each voltage feature was centered using the 250 ms immediately before its feature window. We applied no digital time filter to these voltage features. We computed balanced accuracy within each held-out person and gave all people equal weight.

## Results

| EEG input | Balanced accuracy | 95% participant bootstrap interval |
|---|---:|---:|
| Posterior, first 250 ms | 62.1% | 58.3–66.1% |
| Posterior, before cue | 50.3% | 47.8–52.8% |
| Central, 0.75–2.0 s | 55.7% | 52.8–59.0% |

The early posterior model surpassed the same-channel pre-cue control by 11.8 percentage points (paired 95% interval 7.4–16.1). The frozen early decoder also beat 1,000 within-person, within-run label permutations (one-sided Monte Carlo p = 0.001). Zero of the 1,000 permutations reached the observed score. The permutation reference assumes label exchangeability within each run. The exploratory order check below tests this assumption. Bootstrap intervals reflect variation across confirmation participants for the fixed fitted models.

## Exploratory checks

The same imagery-trained decoder reached 66.1% on 1,080 actual-movement trials with the same cue layout (95% interval 62.2–69.9). The strongest individual time bin was 200–250 ms (62.1%). Early frontal electrodes alone reached 57.1%. These tests support shared cue-aligned information and leave open the roles of eye movements, visual responses, and movement preparation.

Cues usually switched sides. A rule that always predicts a switch after the first trial in each run reached 76.9% balanced accuracy when given the true previous cue. Because this order violates the simple exchangeability assumption, we checked the EEG result another way. Giving the two possible previous cues equal weight within each person, early posterior EEG reached 64.3% and pre-cue EEG 50.8%. The paired gap was 13.5 points (95% interval 8.4–18.1). With this scoring rule, the history-only switch baseline is exactly 50%. A within-run circular-shift check, which retains most serial structure, also put the early score above all 1,000 references. These checks were chosen after the primary analysis.

## Confirmation on unused participants

We then applied the already specified early and pre-cue models to all remaining eligible people from the same study, using the original training group. Of 53 previously unused candidates, 51 met the recording rules (2,293 trials). The early model reached 60.1% balanced accuracy versus 50.0% before the cue. The paired difference was 10.0 points (95% interval 7.2–13.0). Equal weighting by previous cue within people gave a 9.7-point gap (6.0–13.4). The confirmation supports the early association within this dataset. No threshold or feature window was reselected.

## Separate dataset with arrow cues

A similar early classifier reached 70.5% balanced accuracy on held-out people in the Graz BCI Competition IV 2a evaluation recordings, versus 50.4% before the arrow cue. The recorded eye channels alone reached 63.7%. The posterior EEG result persisted after two linear adjustments, including one estimated from dedicated eye-movement calibration recordings. The Graz comparison uses different sensors, cue displays and participants. Both tasks still couple visual direction to the imagery label. [Methods and results](files/graz/README.md)

## Interpretation

This early posterior baseline transfers the instructed-side label across people in the same public dataset. The timing refers to the recording annotation. The display onset was not measured. The design binds cue location to imagined hand. The result therefore cannot distinguish visual evoked activity, eye movements, motor preparation, or other cue-correlated signals. The early and late models also use different features, so their accuracy difference does not rank physiological sources. A test with cue side and imagined hand varied independently, with eye tracking, could distinguish these possibilities. Cross-subject evaluations on this dataset can report an early cue-aligned baseline alongside their main model.

## Reproduce

Run from the draft directory using Python 3.12. The fetch command downloads 144 public EDF files from PhysioNet. The included receipt records their exact hashes and byte sizes. The exploratory execution comparison requires 72 additional source recordings listed in its receipt. Comparisons were computed on CPUs.

```sh
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r files/requirements.txt
.venv/bin/python files/experiments/fetch.py
MNE_DONTWRITE_HOME=true OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 \
  .venv/bin/python files/experiments/analyze.py
```

To reproduce the exploratory checks and the figure after the primary run:

```sh
.venv/bin/python files/experiments/fetch_execution.py
MNE_DONTWRITE_HOME=true OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 \
  .venv/bin/python files/experiments/follow_up.py
.venv/bin/python files/experiments/order_check.py
MPLBACKEND=Agg .venv/bin/python files/experiments/plot_results.py
.venv/bin/python files/experiments/fetch_remaining.py
MNE_DONTWRITE_HOME=true OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 \
  .venv/bin/python files/experiments/remaining.py
```

[PhysioNet EEG Motor Movement/Imagery Database](https://doi.org/10.13026/C28G6P) · [Original BCI2000 study](https://pubmed.ncbi.nlm.nih.gov/15188875/) · [Earlier SciScape analysis](https://sciscape.io/p/7d164798550d2e0cb6583199fe4eaa9a54a136b3a0f169ac2628914ef951adc5) · [Locked protocol](files/experiments/protocol.md) · [Full results](files/experiments/results.json)
