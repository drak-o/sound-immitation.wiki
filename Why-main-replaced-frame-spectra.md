# Why main replaced frame-spectra

`main` is the scorer the program runs. `frame-spectra` is the previous scorer, left on its own branch so the comparison stays readable. The spectral version is longer, it allocates a cost matrix that grows with the square of the clip, and on the shared battery its equal error rate is worse. The loudness version is a single pass, and it is the one that rejects tapping.

## The spectral scorer

At the tip of [`frame-spectra`](https://github.com/drak-o/sound-immitation/blob/frame-spectra/app/score.py) (`6444785`), `app/score.py` is 184 lines. `Scorer.percent` resamples both sides to 16 kHz, then:

1. Cuts the audio into 25 ms frames and hops forward 10 ms.
2. Applies a Hann window, takes the power spectrum, and sums the bins into eight log-spaced bands from 80 Hz to 7.6 kHz.
3. Converts each frame to mean-centred decibels, so a change in gain does not change the frame. This follows the band construction in Seyerlehner, Widmer and Knees (2008). Their window, hop, and band widths are different; the sizes above are this program's.
4. Aligns the clip frames with the take frames by dynamic time warping inside an 80 ms Sakoe-Chiba band (8 hops of 10 ms). The local cost is one minus the cosine similarity of the two 8-band vectors (Foote, 1997, as cited by Seyerlehner et al.).
5. Returns the mean cosine along that path, times 100.
6. If the take's spectral flatness is above 0.5, replaces that percentage with 0.

The flatness term is the spectral flatness measure of Herre, Allamanche and Hellmuth (2001). It is the geometric mean of the band energies divided by their arithmetic mean. Near 1, the spectrum is flat, which is what noise looks like. Near 0, it is tonal.

```
SFM = (product of S_xx(k) for k = 0 .. N-1) ^ (1/N)
      / ( (1/N) * sum of S_xx(k) for k = 0 .. N-1 )
```

In the scorer, `S_xx(k)` is one of the eight band energies, and the ratio is taken per frame:

```python
floored = np.maximum(spectra, 1e-20)
geometric = np.exp(np.mean(np.log(floored), axis=1))
arithmetic = np.mean(floored, axis=1)
flatness = geometric / np.maximum(arithmetic, 1e-20)
```

The gate exists because cosine similarity only sees the direction of the band vector. A clipped breath still scored about 79% against `spongebob-fail`. That breath measured a flatness of 0.55 to 0.64. Every reference clip measured at most 0.20. Above 0.5, the score is forced to 0. On the recorded spectral battery, every breathing take is 0.0. Without the gate, the same kind of breath had scored about 79% against `spongebob-fail`. Nothing is 0.0 as well: a near-silent take does not share the clip's bands.

The warp's cost table is allocated in full:

```python
cost = np.full((row_count + 1, column_count + 1), np.inf, dtype=np.float64)
```

`row_count` and `column_count` are the frame counts. The hop is 10 ms, so the frame count is proportional to the number of samples N. Filling a matrix of that shape is Θ(N²) time and Θ(N²) space. The Sakoe-Chiba band only *writes* a diagonal strip, about 17 cells wide. The allocation still touches every cell. There is no short path for a quiet clip or a matching clip: best, average, and worst case are the same Θ(N²). The spectra themselves are only Θ(N). The quadratic term is the matrix.

That is a lot of mechanism for one percentage. Band edges, a window, a hop, a log conversion, a silence floor inside the log, a cosine, a band limit, a traceback, and a flatness gate all have to be held in mind to change the score. The file is 184 lines after that mechanism had already been revised.

## The loudness scorer

On [`main`](https://github.com/drak-o/sound-immitation/blob/main/app/score.py), `app/score.py` is 33 lines. Most of those lines are the comment that says why the Rabiner and Sambur window is not centred. The calculation is:

```python
actual = _loudness(resample(clip.samples, clip.sample_rate, GENERAL_RATE))
imitation = _loudness(resample(take.samples, take.sample_rate, GENERAL_RATE))
ratio = np.minimum(actual, imitation) / np.maximum(actual, imitation)
return round(float(np.mean(ratio)) * 100, 1)
```

`_loudness` is the sum of absolute samples in each non-overlapping 10 ms frame. At 16 kHz that frame is 160 samples. This is equation 1 of Rabiner and Sambur (1975), with the window taken as the whole frame rather than a centred neighbourhood. Their paper uses the sum to find the ends of an utterance, at 10 kHz, where 10 ms is 100 samples. Here the sum *is* the description of the frame, and frame *k* lines up with frame *k* because both sides were resampled onto the same grid.

```
E(n) = sum of |s(n + i)| for i = -50 .. 50          (Rabiner and Sambur, equation 1)

E(k) = sum of |s(160k + i)| for i = 0 .. 159        (this program)
```

The percentage is the mean of the per-frame ratios. Each ratio is the quieter frame divided by the louder frame.

The work is one pass over the samples, then one pass over the frames. Time is Θ(N) and extra space is Θ(N), for the sample buffers and for a frame vector of length N/160. Best, average, and worst case match, because every sample is visited once and no table is built from pairs of frames. Both branches resample to 16 kHz first, and that FFT resample is O(N log N) whichever score follows it. The gap between the branches is the cost matrix, which only the spectral scorer builds.

The flatness gate is gone. It was solving a spectral failure: a noisy take can point the same way in every band, so cosine calls it a match. Loudness has no bands to fill. A breath is a different shape over time, and on `main` the three breathing takes fail at 13.1, 21.1, and 39.1 with no special case. The edge case the gate existed for does not arise.

## What the battery decided

The full logs are on the [test battery](Test-battery) page. The numbers that chose the branch are these.

| | main (`d097b6f`) | frame-spectra (`d014655`) |
| --- | --- | --- |
| `score.py` | 33 lines on the current tip | 184 lines at `6444785` |
| Time and space of the comparison | Θ(N), Θ(N) | Θ(N²), Θ(N²) |
| Tapping, three clips | 4.2, 0.5, 0.4, all fail | 68.9, 56.1, 51.9, all pass |
| FAR at 50 | 26.7 (4/15) | 46.7 (7/15) |
| FRR at 50 | 22.2 (2/9) | 11.1 (1/9) |
| EER | 21.1 at 53.3 | 24.4 at 57.7 |

Tapping is the practical difference. Three false accepts on the spectral scorer are the tapping recordings. The same files sit near zero on the loudness scorer. Those three trials are what drops the FAR from 46.7 to 26.7.

The tradeoff is the genuine side. Frame-spectra rejects one plausible take out of nine. Main rejects two, and those two scores are low (13.0 and 0.4), not near the line. A scorer that is stricter on real microphone attempts can still be the better separator if it stops treating taps as the clip. The EER is the check that balances those two errors, and it is lower on main: 21.1 against 24.4.

Two results did not decide it, and they are recorded anyway.

- The late start passes on both. Main scores it 65.4, 53.2, and 73.3. Frame-spectra scores it 86.6, 76.9, and 93.2. An 80 ms warp does not turn a 200 ms shift into a rejection on these clips, and the loudness overlap stays above 50 as well. The expected label stays Fail on both logs.
- The identical clip scores 100 on both, and the copy with hiss passes on both. Either scorer can recognise the clip against itself.

## Why the branch is still there

`frame-spectra` was not deleted. It points at `6444785`, the last commit before the loudness scorer landed, and its `score.py` is the 184-line module. `main` continued from that commit. Keeping the branch is what makes the line counts, the cost matrix, and the two logs checkable.

The loudness scorer is the one the round calls, because it is the smaller module, the linear comparison, the lower equal error rate, and the one that marks tapping as a failure.
