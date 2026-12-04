# Dataset A stimuli

Cue images of the calibration task, shown full screen on a black background by
`../../code/stimulus_presentation/Task_1.py` (rasterised with cairosvg at the
screen resolution).

| File | `trial_type` in `_events.tsv` | Sound |
|---|---|---|
| `pause.svg` | `rest` | none |
| `left.svg` | `left` | 1,000 Hz, 100 ms tone |
| `right.svg` | `right` | 1,000 Hz, 100 ms tone |

The tone was generated with `winsound.Beep(1000, 100)` and played through loudspeakers;
no sound file was used.
