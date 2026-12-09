# Sound imitation

When you die in Minecraft, the program locks the keyboard and mouse, plays a clip, and records you imitating it. The same clip repeats until the score reaches 50, or until you press the panic shortcut.

The project sells voice imitation as a videogame penalty. [Mimic Party](https://store.steampowered.com/app/5053820/Mimic_Party/) treats imitation as play. Japanese shows such as *Gaki no Tsukai* treat a repeatable punishment as entertainment. Here a failed imitation is that punishment: the round starts again, and the only input that still works is the panic shortcut. The decision sits in [`app/score.py`](https://github.com/drak-o/sound-immitation/blob/main/app/score.py).

The page at `http://127.0.0.1:8765` is an OBS browser source. Its background is transparent. It draws the reference waveform, the live recording, the countdown, the attempt number, and the pass or fail result. Knowing when the punishment starts matters as much as the score, so a death is read from Minecraft's own log.

## A round

1. A death line for `player_name` appears in `latest.log`.
2. Keyboard and mouse input is swallowed.
3. A random clip plays, with its quiet lead-in cut off.
4. A countdown beeps once per second.
5. The microphone records for the length of the clip.
6. The score is the mean of the per-frame loudness ratios, as a percentage. Both sounds are resampled to 16 kHz. Each frame is the sum of absolute samples over 10 ms (160 samples). The ratio of a frame is the quieter level divided by the louder one.
7. At or above 50, the lock releases. Below it, the same clip plays again.

Deaths already in the log when the program starts are skipped. Chat written during a round is skipped when the round ends, so one death does not start a second round.

Press `panic_shortcut` (default `<ctrl>+<alt>+<f12>`) to abort the round and restore input.

## Branches

Two branches are part of the [repository](https://github.com/drak-o/sound-immitation). [`main`](https://github.com/drak-o/sound-immitation/tree/main) is the current scorer: a loudness ratio, 33 lines, one pass over the samples. [`frame-spectra`](https://github.com/drak-o/sound-immitation/tree/frame-spectra) is kept at `6444785` so the abandoned spectral scorer can still be read: 184 lines, a full dynamic-time-warping cost matrix, and a higher equal error rate.

## Pages

- [Design decisions](Design-decisions)
- [Test battery](Test-battery)
- [Why main replaced frame-spectra](Why-main-replaced-frame-spectra)

## References

Bryan Pardo, B.K. (2018) ‘Vocal Imitation Set v1.1.3: Thousands of vocal imitations of hundreds of sounds from the AudioSet ontology’. Available at: https://doi.org/10.5281/zenodo.1340763.

Herre, J., Allamanche, E. and Hellmuth, O. (2001) ‘Robust matching of audio signals using spectral flatness features’, *Proceedings of the 2001 IEEE Workshop on the Applications of Signal Processing to Audio and Acoustics*, New Paltz, NY, USA: IEEE, pp. 127–130. Available at: https://doi.org/10.1109/ASPAA.2001.969559.

Ionescu, I. (2026) ‘sound-immitation’. Available at: https://github.com/drak-o/sound-immitation.

Mimic Party (2026) Steam. FoliesAPP. Available at: https://store.steampowered.com/app/5053820/Mimic_Party/.

Rabiner, L.R. and Sambur, M.R. (1975) ‘An Algorithm for Determining the Endpoints of Isolated Utterances’, *Bell System Technical Journal*, 54(2), pp. 297–315. Available at: https://doi.org/10.1002/j.1538-7305.1975.tb02840.x.

Foote, J. (1997) ‘Content-Based Retrieval of Music and Audio’, *Proceedings of SPIE 3229, Multimedia Storage and Archiving Systems II*, pp. 138–147. Available at: https://doi.org/10.1117/12.290336.

Seyerlehner, G., Widmer, G. and Knees, P. (2008) ‘Frame Level Audio Similarity — A Codebook Approach’, *Proceedings of the 11th International Conference on Digital Audio Effects (DAFx-08)*, Espoo, Finland. Available at: https://www.cp.jku.at/research/papers/Seyerlehner_etal_DAFx_2008.pdf.
