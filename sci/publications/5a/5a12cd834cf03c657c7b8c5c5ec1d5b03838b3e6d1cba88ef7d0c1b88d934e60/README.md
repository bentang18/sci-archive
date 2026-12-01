# Shuffling frames lets a nonlinear EEG decoder predict audio from the wrong trial

A SciScape study found that randomly splitting neighboring time frames increased speech-envelope decoding correlation by 0.072 during listening. We reproduced its group statistics from the archived participant results. We asked how frame-level splitting affects decoder comparisons in a separate spoken-word production dataset. Linear scores changed little, while the nonlinear model led only when frames from the same trial could enter both training and testing. We also measured how much of the spectrogram could be predicted from the cue schedule alone. A follow-up control shows that the apparent skill can survive deliberately assigning the wrong trial’s audio. The listening and speaking experiments use different data, signals and targets.

## Random frames and held-out time blocks

We used ten participants in SingleWordProductionDutch and reused the dataset authors' feature extraction. For each participant, we fit a separate linear model from intracranial EEG features to 23 log-mel spectrogram bands. Each band describes sound power in a frequency range. We fit scale and PCA within the training fold. Models were scored by mean Pearson correlation across bands and folds.

Shuffled folds gave mean r = 0.703. Contiguous folds gave 0.694, with or without a one-second guard between train and test frames. The shuffled-minus-contiguous gap was 0.009, positive in nine of ten participants. The local experiment plan predicted a gap of at least 0.10 based on temporal overlap in this dataset. The measured gap was smaller. Matching the shuffled training-fold sizes to the guarded folds gave the same 0.703 when rounded. In a control that shifted audio by one tenth of the recording (about 30 seconds for nine people and 28.46 seconds for one), contiguous evaluation still gave r = 0.430. This high value motivated the next test.

## The split changes which model wins

We refit a fixed one-hidden-layer model on each split, using the same fold-level features as the linear model. Mean correlation was 0.846 with shuffled frames and 0.674 with guarded time blocks. The linear model scored 0.703 and 0.694 in those conditions. The nonlinear-minus-linear difference changed from +0.143 to −0.020 (interaction 0.163, paired bootstrap interval 0.119–0.208). To check whether this reversal depends on using chronological blocks, we took the same cue-aligned 2.5-second intervals and compared shuffled frames with shuffled whole trials. Both tests mix different parts of the recording, but the latter prevents different frames from the same word trial from falling on both sides of the split. Training frame counts were equalized per fold. The nonlinear-minus-linear difference was +0.140 with shuffled frames and −0.021 with shuffled trials (interaction 0.161, 95% interval 0.120–0.204). Chronological whole-trial splits gave a nonlinear-minus-linear difference of −0.017. The intervals came from existing trials in the same recordings, so this check addresses frame-level evaluation within this dataset.

We also shuffled 0.5-second chunks and kept their training counts equal to those of the largest time guard. At matched counts, the nonlinear model led by 0.113 on shuffled frames and trailed by 0.007 on shuffled chunks (interaction 0.120, 95% interval 0.087–0.155). Increasing the gap between test chunks and training samples from zero to 0.5 seconds changed the nonlinear-minus-linear difference by a further 0.016. This smaller shift comes from comparisons with fixed test chunks. The split effect appears even when the number of training rows is held fixed. The experiment does not identify which temporal dependency accounts for it.

The reversal persisted after removing the training-derived average waveform by time since the cue. On residual targets, the nonlinear model scored 0.682 under shuffled-frame evaluation versus 0.273 with shuffled whole trials. The linear model scored 0.371 and 0.332. Thus the mean cue-related waveform alone cannot account for the nonlinear random-frame advantage. The test does not separate within-trial interpolation from other recording-specific signals.

## The nonlinear model predicts mismatched trials

We paired every neural trial with the audio from a different trial of the same person. The one-to-one reassignment preserved time since cue within the audio, and no pair retained its original trial. After removing the training-derived average waveform, the nonlinear decoder still scored 0.592 under shuffled-frame evaluation. All ten participants had positive scores. With shuffled whole trials, the same decoder scored −0.003. The linear decoder scored 0.115 and −0.006, respectively. This was one fixed reassignment per person. It shows that sharing neighboring frames can support successful prediction even when the original correspondence between EEG and audio has been broken. [Pairing control](files/study/nonlinear-derangement-results.json)

The nearest training vector gives a simple explanation for how this can happen. We matched each test frame to its closest training EEG vector, without giving the matcher trial IDs or times. With shuffled frames, 99.6% of matches came from the test frame's own trial, and the median within-trial lag across folds was 10 ms. Copying those neighbors' residual targets gave 0.977 correlation with the reassigned audio. With whole trials held out, it gave effectively zero. The neighboring EEG features plainly carry enough information to identify the same trial in the shuffled-frame test. This diagnostic measures nearest neighbors and does not characterize individual predictions of the neural network. [Nearest-neighbor check](files/study/nearest-trial-results.json)

## What the control measures

The protocol displayed a new word about every three seconds. A 30-second shift therefore often places speech at almost the same phase in a different trial. We checked this by comparing fixed 30-second and 31.5-second shifts, and by fitting a template that predicts the typical spectrogram from time since the word cue. Each fold's template was fit using training targets only.

| Target | Cue timing | EEG | Timing + EEG residual | EEG on residual target |
|---|---:|---:|---:|---:|
| Aligned speech | 0.739 | 0.694 | 0.784 | 0.316 |
| 30-second shift | 0.673 | 0.443 | 0.665 | −0.020 |
| 31.5-second shift | 0.672 | 0.285 | 0.666 | −0.009 |

The time template scored higher on aligned audio in six of ten participants and on average. Accounting for trial phase reduced both shifted scores to near zero, while aligned EEG retained positive correlation with residual audio. Adding the EEG-predicted residual to the cue-time template improved raw correlation over the template alone in all ten participants. The mean gain was 0.045 (paired participant bootstrap 95% interval 0.022–0.072). Adding the predicted residual to either shifted target gave no gain in any participant. The residualized targets are a different prediction problem from raw audio and the residual score cannot be subtracted from the raw score to estimate a fraction explained.

An independent review suggested shuffling whole word trials while keeping the targets aligned to the cue clock. This removed the EEG model's residual correlation, from 0.324 with the correct trials to −0.003 with shuffled trials. The timing template remained at 0.730 in both conditions. This check used the first 2.5 seconds of each complete trial and held out contiguous groups of whole trials. Its estimates therefore differ slightly from the complete-recording comparison.

## Scope

In a separate pilot using the public English CerebroVoice recordings, linear regression outscored the nonlinear decoder for both participants under both split rules. The recordings use different features and targets. The reversal in the Dutch dataset therefore did not carry over to this small comparison. [Protocol, participant results and code](files/pilot/README.md)

The cue times are available in this prompted, fixed-timing task. The comparison tests prediction when cue times are known. It does not establish word identity prediction, separate listening from motor activity, or rule out microphone or other artifacts. The dataset authors report a check for acoustic contamination. The analysis here does not repeat that check. Features inherit the authors' whole-recording filters and ±200 ms context, making the test an offline prediction. Guards of at least 0.5 seconds prevent direct overlap in the explicit feature windows. Filter support and recurring task timing can still connect observations across the boundary. The cue-template, shifts, and trial shuffle follow the initial experiment and should be treated as exploratory.

## Reproduce

With Python 3.12, `uv`, Git, and curl available, run:

```sh
sh files/study/reproduce.sh
```

To reproduce the headline wrong-trial result, run `sh files/study/reproduce.sh capacity`. The shorter command above runs the linear and timing analyses. The script downloads a 2.8 GB public data release and checks its hash. If you already have the ZIP, set `SCISCAPE_DUTCH_ARCHIVE` to its absolute path. It pins the authors' source revision and runs in a fresh directory. It uses one thread per numerical backend. Allow space for the extracted data and derived features. The full results are included as JSON. Add `capacity` after the script path to reproduce the nonlinear comparisons, time-gap controls and wrong-trial tests. Allow about 50 minutes for this option on the machine used here. The script checks the new JSON against the archived outputs. Different numerical systems may differ in their last digits.

[Public Dutch dataset](https://osf.io/nrgx6/) · [Reference feature pipeline](https://github.com/neuralinterfacinglab/SingleWordProductionDutch) · [SciScape listening study](https://sciscape.io/p/5b46c7975945e7cf8f84cf63fbdc92cde65c7553132bfc81776f4f637051c216) · [Primary scores](files/study/results.json) · [Nonlinear whole-trial comparison](files/study/trial-capacity-results.json) · [Timing controls](files/study/timing-results.json) · [Cue-aligned trial shuffle](files/study/checks-results.json) · [Chunk and gap comparison](files/study/purge-results.json) · [Matched frame count](files/study/matched-chunk-results.json)
