# A motor-imagery study pooled 75 trials of a different task with left/right trials

We checked a SciScape analysis that compared electrical activity just before and during imagined movements. The report interpreted its labels as left versus right fist imagery. PhysioNet reuses the same two event codes for both-fist versus both-foot imagery in other runs.

## Reproduction and correction

We verified the SCI bundle offline, reacquired all 22 recordings from PhysioNet, checked each file against the source hashes, and matched the event sequence to the recording annotations. Task identity follows from the PhysioNet run-number protocol. Replaying the published code reproduced all 330 trial rows, published classifier results, and bootstrap intervals byte for byte. We found that five recordings (75 trials) belonged to the both-fists versus both-feet task. Restricting the independent cohort to left/right imagery changed the beta power-decrease AUC from 0.462 to 0.512. Both values are near chance. We treat right imagery as the positive label in the corrected analysis. AUC is the probability that the feature ranks a randomly selected positive trial above a negative trial, with ties split equally.

## Testing two analysis choices

First, we tested whether pre-cue entropy added predictive value to the during-trial sensorimotor features. The earlier study compared the feature families separately. We fit an additional model on the same four development people, using both feature families, and scored each model on the same four test people. The combined model reached 51.1% balanced accuracy, compared with 50.6% for the during-trial features alone. The test has four independent participants, so it leaves the size of a possible incremental effect uncertain.

Second, we compared a fixed left-minus-right sensor contrast with the original bilateral average on the corrected unilateral trials. We specified the contrast before computing it. The fixed contrast in 7.5–12.5 Hz power decrease reached an AUC of 0.620, compared with 0.467 for the bilateral average on the same 180 independent trials. The corresponding beta contrast reached 0.512. The four participant AUCs for the mu contrast were 0.462, 0.595, 0.792, and 0.599. The labels also identify the side of the visual cue. This result shows label information in the contrast and leaves its physiological origin unresolved.

The signed report gives an embedding dimension of 2 in its main methods, while the code passes 3 and counts templates as matches with themselves. We retained the published feature for the comparisons above, then recomputed sample entropy with length-2 templates and distinct pairs. All 255 corrected trials remained usable. With equal weight for each of the four test participants, the combined classifier reached 49.7% using the revised feature, compared with 51.3% using the published feature and 50.4% using power alone. [Sample entropy definition](https://physionet.org/content/sampen/1.0.0/) · [Entropy check](files/replay/entropy-results.json)

## Reproduce

Run this command from the draft directory with `uv`, `curl`, and a network connection. It creates a new temporary directory, installs the replay dependencies, verifies the downloaded source, and checks all 22 public EDFs before replaying the analysis. The results shipped with the draft remain available for comparison. A byte comparison tests agreement with this run and can be sensitive to floating-point library differences across systems.

```sh
sh files/replay/reproduce.sh
```

The byte-level check covers the core analysis and interval scripts. The original sensitivity sweeps were outside our replay.

[Original SciScape analysis](https://sciscape.io/p/7d164798550d2e0cb6583199fe4eaa9a54a136b3a0f169ac2628914ef951adc5) · [PhysioNet protocol](https://archive.physionet.org/pn4/eegmmidb/) · [Exact replay comparison](files/replay/replay-comparison.json) · [Corrected task results](files/replay/task-controls.json) · [Laterality results](files/replay/laterality.json)
