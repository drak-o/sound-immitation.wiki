# Design decisions

The program is a locked imitation round for one Minecraft death. Each module owns one of those jobs. [`Scorer.percent`](https://github.com/drak-o/sound-immitation/blob/main/app/score.py) is the only scoring call the round makes, so the rest of the program does not know whether the percentage came from loudness or from a spectrum.

| Module | What it owns |
| --- | --- |
| `main.py` | Loads config, tails the log, and starts a round on each death. |
| `app/chat.py` | Reads `latest.log` and decides that a chat line is this player's death. |
| `app/config.py` | Reads `config.json` into one frozen config. |
| `app/input_lock.py` | Swallows keyboard and mouse until the panic shortcut. |
| `app/audio.py` | Plays the clip, counts down, records the take, and resamples. |
| `app/round.py` | Repeats one clip until the score passes, or until panic. |
| `app/score.py` | Turns a clip and a take into a percentage. |
| `app/overlay_server.py` and `overlay/` | The local page OBS embeds. |
| `tests/test_rates.py` | The imitation battery. |

This runs on Windows. The input lock uses pynput, and the default log path is under `%APPDATA%`.

## Death detection

A punishment has to start when the player dies, and it has to start from something OBS and Minecraft already produce. The program tails `latest.log`. It does not read game memory and it does not watch the screen.

`ChatWatch` does not hold the file open. On Windows a standing read handle blocks Minecraft from renaming `latest.log` when the game starts. Each poll opens the file, reads, and closes it. The watcher remembers the device, the inode, and the creation time. A replaced or shortened log is read from the beginning. Until then, reading continues from the last offset.

Lines that are already in the file when the program starts are skipped. `drain` seeks to the end. After a round, `drain` runs again, so chat written while the player was locked does not become a second round.

A death is an English vanilla message. The line must start with `player_name` and a space. The remainder must start with one of a fixed set of suffixes. `was ` and `fell ` are prefixes on purpose: they cover every variant of those verbs, including an item tail such as `using Diamond Sword`. Colour codes and a leading `[Not Secure] ` are stripped before the match.

## The locked round

Failure has to be a retry, and the player has to be unable to leave it. `InputLock` suppresses the keyboard and the mouse with pynput. The only binding that still fires is `panic_shortcut`. The listeners are stopped on the way out of the round, and again from `atexit`, so a crash still gives the keyboard back.

`RoundController` picks one clip when the death arrives and keeps that same clip for every attempt. A new random clip on each failure would be a different game. The attempt number goes up, the overlay shows it, and the lock stays down until the percentage is at least `threshold_percent`. That value ships as 50 in `config.json`.

Playback drops the quiet lead-in first. The start of the sound is the first 10 ms whose mean absolute level is at least 2% of the peak. The clip then begins on the countdown, and the recording window matches the part the player heard.

The countdown is one beep per second, for `countdown_seconds` (at least 1, default 3). With `countdown_sound` unset, the beep is a 40 ms tone at 48 kHz. With a file set, only the first 0.3 seconds are used, so the tick finishes inside the one-second gap. Playback and recording use the Windows default devices. Abort is checked about 20 times a second, on each 50 ms chunk, so the panic shortcut cuts the round short.

The microphone records for the length of the clip. The result stays on the overlay for 1.5 seconds, still inside the lock. Then the round either ends or the same clip plays again.

## The overlay

The page is served on `127.0.0.1` only, on `overlay_port` (8765 by default). It is a FastAPI app with a websocket and the static files in `overlay/`. OpenAPI is left off. The files are sent with `Cache-Control: no-store`, so OBS picks up a reloaded page.

The background is transparent, which is what a browser source needs in order to sit over the game. White text is drawn with a shadow so it stays readable on a bright frame. The waveform is 400 columns. Drawing and scoring both resample to 16 kHz (`GENERAL_RATE`), so a column and a scoring frame are slices of the same second. A partial take is still drawn at full length, with the unread tail left at zero. Drawing only the prefix would stretch those samples across every column.

The server pushes five messages: the reference peaks and the attempt, the countdown numeral, the live peaks, the percentage and the pass or fail flag, and `idle` when the lock lifts. The page does not drive the round. The socket is read only so a closed browser is noticed.

## The score

`Scorer` stores the reference and the take as contiguous NumPy arrays of samples. The reductions are then vector operations: a reshape, a sum, an element-wise ratio, a mean. A Python list would make that sum run sample by sample in the interpreter.

On `main` the percentage is a loudness ratio.

1. Both sides are resampled to 16 kHz.
2. Each side is cut into non-overlapping 10 ms frames. At 16 kHz that is 160 samples. A trailing partial frame is dropped.
3. The loudness of a frame is the sum of the absolute samples in it.
4. Each pair of frames at the same index contributes the quieter sum divided by the louder sum. That ratio sits between 0 and 1.
5. The percentage is the mean of those ratios, times 100, rounded to one decimal.

The sum is equation 1 of Rabiner and Sambur (1975), rewritten for this rate and this alignment. Their sum is centred, because they store the energy at one time index and use it to find the ends of an utterance. Here the energy is the whole description of the sound, and frame *k* of the clip is compared with frame *k* of the take. Both sides share the sample rate and the time grid, so the window does not need a centre.

```
E(n) = sum of |s(n + i)| for i = -50 .. 50          (Rabiner and Sambur, equation 1)

E(k) = sum of |s(160k + i)| for i = 0 .. 159        (this program, 10 ms at 16 kHz)
```

The live pass line is `threshold_percent`. The battery's pass line is a separate constant, fixed at 50, so a change to `config.json` does not move the recorded rates.

Resampling to 16 kHz is shared with the spectral scorer. `scipy.signal.resample` does that with an FFT, which is O(N log N) in the number of samples. The comparison that replaced the spectral scorer is the frame reduction and the mean ratio, and that part is one pass: Θ(N) time and Θ(N) extra space, in the best, average, and worst case. The cost does not depend on what the samples contain. The [comparison with frame-spectra](Why-main-replaced-frame-spectra) is about the cost matrix that this pass does not build.

## The silence guard

An early nothing-trial was a buffer of zeros. A microphone cannot produce that buffer, and a file of digital silence is not one of the recordings. Special-casing it added a condition and an extra variable to `score.py`. Both were removed. The nothing case in the battery is the recording `tests/recordings/nothing.wav`.

The battery log for `main` was written at `d097b6f`, while a guard still dropped frames that were silent on both sides. Later, the frame value changed from a mean to a sum. Every frame is scaled by the same 160 samples, so the ratio of two frames is unchanged. The published table is that log.

## The late start was left as specified

The impostor "the same sound, started late" inserts 200 ms of silence and drops the end, so the take stays the length of the clip. On `main` those three clips score 65.4, 53.2, and 73.3. All three pass. The test still expects a fail.

Moving the offset, or relabeling the case as a genuine pair, would make the battery agree with the scorer after the fact. The case stays an impostor, and the false accepts stay in the log. The same choice is recorded for `frame-spectra`, where the late-start scores are higher still.

## How the code stays small

Python is formatted with Black at its default width of 88. The overlay is formatted with Prettier. Names and the text the program prints are English, next to the code that prints them.

A comment records a contract or a reason the names do not carry: why the log file is closed after every read, why the Rabiner window is not centred, why a take is padded to the clip before scoring. A function that would be called once in the same file is written at the call site, with a comment on the number. A real algorithm that is called once stays named. On the spectral branch that is why the band spectra and the warp stayed as functions even though each had a single caller. On `main` the loudness reduction stays named because both the clip and the take go through it.
