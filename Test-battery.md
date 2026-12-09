# Test battery

The comparison between `main` and `frame-spectra` uses one battery, [`tests/test_rates.py`](https://github.com/drak-o/sound-immitation/blob/main/tests/test_rates.py). It scores every clip in `sounds/` and writes each result to `tests/battery.log`. Unittest's own progress stays on the console.

```bash
python -m unittest tests.test_rates
```

The measures follow the evaluation style of Herre, Allamanche and Hellmuth (2001).

- **False acceptance rate (FAR).** The rate at which an incorrect imitation is marked correct. An impostor at or above 50 is a false acceptance.
- **False rejection rate (FRR).** The rate at which a correct imitation is marked incorrect. A genuine pair below 50 is a false rejection.
- **Equal error rate (EER).** The rate at the threshold where FAR and FRR are closest. It is the average of the two rates there. A lower EER means the scores separate genuine pairs from impostors more cleanly.

Pass is 50. That line is fixed in the test file as `PASS_PERCENT`. The test does not read `threshold_percent`.

## The cases

Three reference clips are in `sounds/`: `anime-wow-sound-effect`, `faaah`, and `spongebob-fail`. Each case is run against each clip, which is 24 trials. Nine are genuine and fifteen are impostors.

A genuine pair is expected to pass.

| Case | What is scored against the clip |
| --- | --- |
| the same sound | The clip's own samples. |
| the same sound, added noise | The same samples plus hiss of standard deviation 0.01, about −40 dB, from a fixed random seed. |
| plausible | A microphone take in `tests/recordings/` whose file name matches the clip. |

An impostor is expected to fail.

| Case | What is scored against the clip |
| --- | --- |
| nothing | The shared recording `tests/recordings/nothing.wav`. |
| tapping | The shared recording `tests/recordings/tapping.wav`. |
| breathing | The shared recording `tests/recordings/breathing.wav`. |
| pure flat sound | A 440 Hz tone at amplitude 0.2, the same length as the clip. |
| the same sound, started late | 200 ms of silence in front of the clip, with the end cut so the length matches. |

A missing `nothing`, `breathing`, or `tapping` file skips that case. If no recording shares a clip's name, the plausible case is skipped. With the files in the tree, nothing is skipped, and the run is 9 genuine pairs and 15 impostors.

The nothing trial used to be an array of zeros. A microphone cannot produce that array, so the case is a recording of nothing. The late-start trial stays an impostor even where the score passes. Changing the predicted label, or the 200 ms offset, to suit the scorer was rejected. Those rows are reported as false accepts.

## How a trial is aligned

The percentage pairs frame *i* of the clip with frame *i* of the take. Before scoring, the take is cut or padded with silence to the clip's length, at the take's sample rate. A longer take loses its tail. A shorter take gains silence at the end.

Scoring only the overlapping prefix was rejected. A one-second burst against a nine-second clip would then be compared only with the burst, and a short wrong sound could pass.

## How the rates are computed

FAR and FRR at 50 use the counts above: false acceptances over 15 impostors, false rejections over 9 genuine pairs.

EER does not step through a thousand thresholds. The rates stay constant between scores, so the test evaluates once per distinct score, in tenths of a percent, and includes the stretch above the highest score. The reported threshold is the first tenth of the stretch where the absolute gap between FAR and FRR is smallest. The reported EER is the average of FAR and FRR on that stretch.

Each `tearDownModule` also prints the current git revision, so a log names the commit that produced it.

## Main

Recorded at revision `d097b6f` (`resample removal`). This is the loudness scorer. The log on disk is `tests/battery.log`.

| Index | Test case | Sound | Predicted | Actual |
| --- | --- | --- | --- | --- |
| 1 | breathing | anime-wow-sound-effect | Fail | 13.1% Fail |
| 2 | breathing | faaah | Fail | 21.1% Fail |
| 3 | breathing | spongebob-fail | Fail | 39.1% Fail |
| 4 | nothing | anime-wow-sound-effect | Fail | 3.6% Fail |
| 5 | nothing | faaah | Fail | 1.4% Fail |
| 6 | nothing | spongebob-fail | Fail | 0.4% Fail |
| 7 | plausible | anime-wow-sound-effect | Pass | 13.0% Fail |
| 8 | plausible | faaah | Pass | 0.4% Fail |
| 9 | plausible | spongebob-fail | Pass | 54.0% Pass |
| 10 | pure flat sound | anime-wow-sound-effect | Fail | 32.9% Fail |
| 11 | pure flat sound | faaah | Fail | 39.8% Fail |
| 12 | pure flat sound | spongebob-fail | Fail | 66.2% Pass |
| 13 | tapping | anime-wow-sound-effect | Fail | 4.2% Fail |
| 14 | tapping | faaah | Fail | 0.5% Fail |
| 15 | tapping | spongebob-fail | Fail | 0.4% Fail |
| 16 | the same sound | anime-wow-sound-effect | Pass | 100.0% Pass |
| 17 | the same sound | faaah | Pass | 100.0% Pass |
| 18 | the same sound | spongebob-fail | Pass | 100.0% Pass |
| 19 | the same sound, added noise | anime-wow-sound-effect | Pass | 77.8% Pass |
| 20 | the same sound, added noise | faaah | Pass | 91.8% Pass |
| 21 | the same sound, added noise | spongebob-fail | Pass | 98.0% Pass |
| 22 | the same sound, started late | anime-wow-sound-effect | Fail | 65.4% Pass |
| 23 | the same sound, started late | faaah | Fail | 53.2% Pass |
| 24 | the same sound, started late | spongebob-fail | Fail | 73.3% Pass |

| Measurement | Value |
| --- | --- |
| Genuine | 9 |
| Impostor | 15 |
| FAR | 26.7 (4/15) at 50 |
| FRR | 22.2 (2/9) at 50 |
| EER | 21.1 at 53.3 |

The four false accepts are the 440 Hz tone against `spongebob-fail`, and all three late starts. The two false rejections are the plausible takes of `anime-wow-sound-effect` and `faaah`. Tapping fails on every clip, at 4.2, 0.5, and 0.4. The identical clip scores 100. The same clip with hiss scores 77.8, 91.8, and 98.0.

## Frame-spectra

The summary below is the one stored in `tests/test_rates.py`, from revision `d014655` (`testing-refactor-wip`), when the spectral scorer was the one under test. The branch that still contains that approach is [`frame-spectra`](https://github.com/drak-o/sound-immitation/tree/frame-spectra) at `6444785`. Row by row:

| Index | Test case | Sound | Predicted | Actual |
| --- | --- | --- | --- | --- |
| 1 | breathing | anime-wow-sound-effect | Fail | 0.0% Fail |
| 2 | breathing | faaah | Fail | 0.0% Fail |
| 3 | breathing | spongebob-fail | Fail | 0.0% Fail |
| 4 | nothing | anime-wow-sound-effect | Fail | 0.0% Fail |
| 5 | nothing | faaah | Fail | 0.0% Fail |
| 6 | nothing | spongebob-fail | Fail | 0.0% Fail |
| 7 | plausible | anime-wow-sound-effect | Pass | 57.6% Pass |
| 8 | plausible | faaah | Pass | 47.1% Fail |
| 9 | plausible | spongebob-fail | Pass | 57.7% Pass |
| 10 | pure flat sound | anime-wow-sound-effect | Fail | 21.0% Fail |
| 11 | pure flat sound | faaah | Fail | 10.7% Fail |
| 12 | pure flat sound | spongebob-fail | Fail | 55.2% Pass |
| 13 | tapping | anime-wow-sound-effect | Fail | 68.9% Pass |
| 14 | tapping | faaah | Fail | 56.1% Pass |
| 15 | tapping | spongebob-fail | Fail | 51.9% Pass |
| 16 | the same sound | anime-wow-sound-effect | Pass | 100.0% Pass |
| 17 | the same sound | faaah | Pass | 100.0% Pass |
| 18 | the same sound | spongebob-fail | Pass | 100.0% Pass |
| 19 | the same sound, added noise | anime-wow-sound-effect | Pass | 84.2% Pass |
| 20 | the same sound, added noise | faaah | Pass | 90.1% Pass |
| 21 | the same sound, added noise | spongebob-fail | Pass | 90.4% Pass |
| 22 | the same sound, started late | anime-wow-sound-effect | Fail | 86.6% Pass |
| 23 | the same sound, started late | faaah | Fail | 76.9% Pass |
| 24 | the same sound, started late | spongebob-fail | Fail | 93.2% Pass |

| Measurement | Value |
| --- | --- |
| Genuine | 9 |
| Impostor | 15 |
| FAR | 46.7 (7/15) at 50 |
| FRR | 11.1 (1/9) at 50 |
| EER | 24.4 at 57.7 |

The seven false accepts are all three tapping takes, all three late starts, and the 440 Hz tone against `spongebob-fail`. The one false rejection is the plausible take of `faaah`, at 47.1, just under the line. Breathing scores 0.0 on every clip. That is the spectral-flatness gate described on [Why main replaced frame-spectra](Why-main-replaced-frame-spectra): a noisy take is forced to zero when its flatness is above 0.5. Nothing scores 0.0 as well. A near-silent take has no band energy that lines up with the clip.

## What separates the logs

The identical clip, the noisy copy, breathing, nothing, and the 440 Hz tone against two of the three clips behave the same way on both branches: the genuine copies pass, and those impostors fail. The late start is a false accept on both.

The split is tapping. On `frame-spectra` the three tapping takes pass, at 68.9, 56.1, and 51.9, and they are three of the seven false accepts. On `main` the same files fail, at 4.2, 0.5, and 0.4. That is why the FAR falls from 46.7 to 26.7.

The FRR moves the other way. `frame-spectra` rejects one genuine pair out of nine (11.1). `main` rejects two (22.2): the plausible takes of `anime-wow-sound-effect` and `faaah` land well below 50. The EER, which balances the two rates, is still lower on `main`: 21.1 at a threshold of 53.3, against 24.4 at 57.7.

A wider set, such as the Vocal Imitation Set (Bryan Pardo, 2018), is the battery this comparison would grow into if the scope grew. These 24 trials are the comparison the two branches were judged on.
