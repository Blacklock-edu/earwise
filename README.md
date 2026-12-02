# Earwise

A single-page ear-training app that runs in the browser. Open `index.html`; there's nothing to install or build.

## Exercises

- **Notes:** name a pitch on a colour-coded piano keyboard. You can turn on a C reference note before each one, and choose a 1- or 3-octave range.
- **Intervals:** played going up, going down, together, or mixed.
- **Chords:** 11 chord types, played as a block, an arpeggio, or both.
- **Scales:** 12 scales and modes, played going up, or up and back down.

## Features

- **Levels:** six per exercise. Get 9 of your last 10 answers right to unlock the next level.
- **Weak spots come up more:** answers you miss more often are asked more often.
- **Confusion checks:** pairs you've mixed up twice or more come back as two-choice questions.
- **Instruments:** piano, guitar, strings, organ, mallet, sine, or a random one each question. All are synthesized with the Web Audio API.
- **Progress charts:** daily accuracy and average answer time, plus per-note accuracy shown on the keys.
- **Keyboard shortcuts:** Space replays, Enter goes to the next question, number keys pick an answer, and in Notes the letter keys C D E F G A B also work.

Progress is saved in your browser's `localStorage`.
