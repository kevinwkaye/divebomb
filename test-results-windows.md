# Divebomb render test

## Bass tracking

Bend 1 OCT UP at toe in Live Classic. Pitch of the shifted note against a true octave.

| Model | Low B | Low E | A 55 | E 82 | A 110 |
| --- | --- | --- | --- | --- | --- |
| FIVE | -4.0 c | +3.0 c | +2.7 c | +1.4 c | +2.7 c |
| DUAL | -4.0 c | +3.0 c | +2.7 c | +1.4 c | +2.7 c |
| NEON | -4.0 c | +3.0 c | +2.7 c | +1.4 c | +2.7 c |
| BASS | -4.0 c | +3.0 c | +2.7 c | +1.4 c | +2.7 c |

A fading low B, 1.5 s into its decay (about 24 dB down): -4.0 cents.
Bass 1 OCT DN from 82 Hz: -2.6 cents.
Bass input, Low Anchor Auto, 1 OCT DN from 82 Hz: the dropped note's low end +0.0 dB against the anchor off.

## Steady notes

A sine held 3 s, Classic, Low Anchor off: the shifted note and what's left at the dry pitch, against 0.30 in.

| Note | 1 OCT UP | dry left | 1 OCT DN | dry left | 5TH UP | dry left |
| --- | --- | --- | --- | --- | --- | --- |
| Low B (31 Hz) | 0.30 | 0.00 | 0.30 | 0.01 | 0.30 | 0.01 |
| Low E (41 Hz) | 0.29 | 0.00 | 0.30 | 0.00 | 0.30 | 0.00 |
| A (55 Hz) | 0.30 | 0.00 | 0.30 | 0.00 | 0.30 | 0.00 |
| Guitar low E (82 Hz) | 0.30 | 0.00 | 0.29 | 0.00 | 0.29 | 0.00 |
| A (110 Hz) | 0.30 | 0.00 | 0.29 | 0.00 | 0.29 | 0.00 |
| E (330 Hz) | 0.30 | 0.00 | 0.30 | 0.00 | 0.30 | 0.00 |
| A (440 Hz) | 0.29 | 0.00 | 0.30 | 0.00 | 0.30 | 0.00 |

## Level

756 renders (every setting of every model, plucked, pad and late start, in all three modes): wet level never more than 20 dB under the input unless listed as a failure.

## Footswitches

Hammer presses land in the buffer they're pressed in. Combos take both presses back. A tap on D latches the shift layer and a hold is momentary.

Treadle swept heel to toe by MIDI every 9 ms: largest step 0.0012 of the travel per 64-sample buffer, 0.000 from toe once the last value arrives.

## Latency

How long after you pluck the shifted note arrives (Bend 1 OCT UP at toe, Low Anchor off), measured on the note's attack. Ableton adds its own buffer on top: 1.3 ms at 64 samples, 2.7 ms at 128, each way. The dry signal and the Low Anchor band arrive with no delay.

| Note | Live Classic | Live Chords | Studio | Studio, Bass model |
| --- | --- | --- | --- | --- |
| Low B (31 Hz) | 23.7 ms | 9.2 ms | 20.6 ms | 43.5 ms |
| Low E (41 Hz) | 24.1 ms | 9.1 ms | 21.7 ms | 43.9 ms |
| Guitar low E (82 Hz) | 13.9 ms | 12.5 ms | 24.0 ms | 42.6 ms |
| A (110 Hz) | 5.5 ms | 5.9 ms | 21.6 ms | 39.0 ms |
| E (330 Hz) | 2.7 ms | 4.2 ms | 20.6 ms | 41.8 ms |
| A (440 Hz) | 2.1 ms | 4.2 ms | 20.8 ms | 42.3 ms |

## CPU

One instance at 48 kHz, the heaviest setting (NEON octave morph with the shift layer on, four voices), as a share of one core on the machine that ran this test.

| Buffer | Live Classic | Live Chords | Studio |
| --- | --- | --- | --- |
| 64 samples | 1.4% | 2.5% | 4.4% |
| 128 samples | 1.4% | 2.6% | 4.3% |

All checks passed.
