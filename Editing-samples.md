# Editing samples

Select a sample in the SAMPLE view's list to edit it. Everything here works without a sampler connected.

![Editing a sample](images/edit-sample.png)

Above the waveform are the sample's **name** (type to rename it), its rate, number of samples and length, and badges:

- `SAMPLER RATE, 7.9KHZ BANDWIDTH`: the rate is one of the sampler's. `NOT A SAMPLER RATE` means it will be resampled
  when sent.
- `FITS: THE SAMPLER ENDS IT AT THE LOOP END`: the sample is longer than the sampler can hold, but its loop ends in
  time, so it plays the same.
- `TOO LONG` or `LOOP END PAST THE SAMPLER'S 0.83S`: the sampler can't hold it as it is. See
  [Fitting in the sampler](#fitting-in-the-sampler).
- `FROM THE SAMPLER`: received from the sampler, or loaded from a disk image. See
  [Received samples](#received-samples).

## The waveform

![The waveform](images/edit-wave.png)

- The markers **S** and **E** are START and END, **LS** and **LE** the loop start and loop end. Drag them to move
  the points. A marker you grab also selects its parameter, so the DATA knob or the arrow keys then move it one sample
  at a time.
- **Zoom** with the mouse wheel, around the pointer, down to single samples. Double click to zoom in. **−**, **+** and
  **ALL** zoom out, in and to the whole sample, and **START**, **LOOP START**, **LOOP END** and **END** zoom to a point.
- **Move** the view by dragging, or with Shift and the mouse wheel. The strip under the waveform shows the whole
  sample and where the view is; click it to move there.
- What isn't used is dimmed: before START and after END.
- The red dashed **SAMPLER LIMIT** line shows where the sampler's 32752 samples end, counted from START.
- An attack, a fade out and a crossfade loop are drawn on it: the curves at START are the attack, those at END the
  fade out, and the shaded parts before the loop start and before the loop end are the two sides of the crossfade.
- While a note plays the sample, a line shows where each voice is playing.

## Points and scan mode

| Parameter | |
|---|---|
| **START** | Where playing starts. |
| **END** | Where a one shot stops. The loop ends at END at the latest: moving END before the loop end pulls the loop end with it. |
| **SCAN** | As on the sampler: **ONE** shot plays until the key is let go, **LOOP** repeats the loop, **ALT** plays the loop back and forth, **DRUM** (drum trigger) plays to the end whatever the key does. |
| **DIR** | **FWD**, or **REV** to play from END back to START, as the sampler's SCAN DIRECTION. A loop then plays mirrored. |
| **LOOP START**, **LOOP END** | The loop. |

The detail on the display shows each point in seconds. As on the sampler, START can be inside the loop, after the loop
start: the sample then plays from START to the loop end once, and loops back to a loop start before it.

**PLAY** (hold it) plays the sample at its own pitch.

## Finding a loop

**FIND LOOP** looks inside the loop for a smaller one that is heard as little as possible:

- **a smooth jump**: the sound around the loop end is like the sound around the loop start, so the jump back doesn't
  click
- **no step in level**: the level at the end of the loop is the level at its start, so it doesn't pump at every turn,
  as a loop over a dying sound does. How the level moves within the loop (a tremolo, voices beating) is part of the
  sound and is kept.
- **as long as it can be**: a short loop repeats often and is heard. The longest the loop can be is 90% of the one
  it looks in.

Set SCAN to LOOP and the loop roughly around the part to loop, then press FIND LOOP. If you aren't satisfied, press it
again: it looks inside the loop it found for a smaller one, and so on. **BACK** goes back to the loop before the last
find, one find at a time.

![FIND LOOP on a string pad: a 1.11 s loop inside the 1.6 s one, the jump -20 dB, no step in level](images/edit-find-loop.png)

The line beside the buttons tells how the loop came out: its length, how much the jump differs from what it continues
(`JUMP -20DB`: under about -30 dB it is smooth), and the step in level. A jump that isn't smooth is what
[CROSSFADE](#crossfade) is for: a sustained sound like this pad, with voices beating, has no perfect place to jump,
and a crossfade of some tens of ms smooths it.

FIND LOOP is for a forward loop (an alternating loop has no jump). It looks at the sample as it plays, without the
crossfade, which is made again for the new loop. The loop points can be set on a sample from the sampler too: its
crossfade needs ALLOW EDITS.

## Fitting in the sampler

The sampler holds at most **32752 samples** per slot: 0.83 s at its highest rate, 39.6 kHz, and twice as long at each
octave lower. A looped sample fits if its loop ends within the limit, as the sampler stops at the loop end.

![A sample too long for the sampler](images/edit-too-long.png)

Here the loop ends at 1.65 s, past the 0.83 s the sampler holds at 39.6 kHz. There are two ways to make it fit:

- move the loop and END earlier, or START later
- **resample** it to a lower rate: at 19.8 kHz the sampler holds 1.66 s. That is what was done to it in the picture at
  the top of the page. A lower rate sounds duller, as on the sampler.

## Edits that lose nothing

The edits below are settings. A sample keeps its **original**, as it was loaded, and is made again from it with the
edits whenever one of them or a point changes. So you can normalize after moving START, or go back to the original
rate, and nothing is lost. What plays, what the waveform shows, and what is sent or saved is the edited sample.

### Resample

**RESAMPLE TO** sets the rate: **OWN** for the original's rate, or one of the sampler's 41 rates, a semitone apart,
from 39.6 kHz down to 3.9 kHz. The display shows the longest sample the sampler holds at that rate (`MAX 1.66S`). The
points stay at the same times, and the keygroups play the sample at the same pitch.

### Attack

The sampler has no attack setting, so **ATTACK** renders one into the sample: what plays first fades in from silence.

- **LENGTH**: in ms, OFF for none.
- **SHAPE**: **LIN** rises evenly, **CURVE** starts slower, like an exponential attack.

The attack starts at START (at END when reversed) and has to end before the loop starts.

### Fade out

**FADE OUT** renders the other end: what plays last fades to silence at END. With it, a one shot or a drum can be cut
short, END moved well before its natural end, without a click where it stops, and then trimmed to save memory (see
[TRIM](#trim)).

- **LENGTH**: in ms, OFF for none, at most all that plays.
- **SHAPE**: **LIN** falls evenly, **CURVE** falls fast and then slower, like the release.

![A snare cut short at END, its last 40 ms faded out](images/edit-fade-out.png)

The fade ends at END (at START when reversed, where playing ends then). It is for samples that aren't looped: a
looped sample plays on while the key is held, and its release fades it out.

### Crossfade

**CROSSFADE** smooths the jump at the end of a forward loop, so it doesn't click: the last part of the loop fades
into what comes just before the loop start.

- **LENGTH**: in ms, OFF for none. It can't be longer than the room there is before the loop start.
- **SHAPE**: **LIN** for a steady sound, alike on both sides of the loop. **EQP** (equal power) keeps the level when the
  two sides differ, as with noise.

### As sent: normalize and 12 bit

In the **AS SENT** box on the left:

- **NORMALIZE**: the part between START and END brought to full level. Loaded files start with it on.
- **12 BIT**: the sample reduced to the 12 bit values the sampler keeps, to hear it as the sampler will play it.

The line under them shows the peak level, and what happens when the sample is sent (`MADE 12 BIT WHEN SENT`).

### RESET EDITS and APPLY EDITS

**RESET EDITS** takes away all the edits above: the sample is its original again, at the original rate.

**APPLY EDITS** writes the edits into the sample: the sample as it sounds becomes its new original, and only START to
END of it is kept (from the loop start, if that is before START). Use it to keep a part of a long recording, for
example:

![A long recording, with START to END set](images/edit-portion.png)

Here 1.5 s of a 7 s recording is used, `USING 1.50S OF 7.00S`, resampled to 19.8 kHz. After APPLY EDITS, the sample is
those 1.5 s at 19.8 kHz, with no edits left to undo:

![After APPLY EDITS](images/edit-applied.png)

It asks first. The original as loaded is let go: RESET EDITS then goes back to this new version. A memory file saved
before still has the original. The button is greyed out when there is nothing to write or cut.

### TRIM

**TRIM** cuts off what doesn't play: the audio before START (or before the loop start, if that is earlier) and after
END, from the original too. The sample sounds the same, it only takes less memory: for a sampler or a player with
little room. Unlike APPLY EDITS it changes nothing else, so it works for a sample **from the sampler** too, which
still plays exactly as it came. Its edits stay as they are; a resampled or crossfaded sample is trimmed with
APPLY EDITS instead, as those edits use more of the original than plays.

![A sample from the sampler, received whole: TRIM keeps 1.30 s of 1.70 s](images/edit-trim.png)

It asks first, and what is cut off is let go; a memory file saved before still has it. The button is greyed out when
all of the sample plays.

## Making a sample smaller

The sampler's memory is small, and a player like the SM-87 on an FM-1 has less. Two helpers find what a sample can do
without. Both look at the original as loaded, so a fade out or a resampling already made doesn't change what they
find. Their THRESHOLD is kept for the next sample.

### FIND END

**FIND END** finds where a one shot's sound has died away: the point after which nothing that plays comes up to
**THRESHOLD**, in dB under the loudest of what plays. The waveform marks it (`UNDER -40DB`) and shades what would go,
and the line under it says how much that is.

![FIND END on a tom: under -40 dB for good from 0.51 s, two thirds of it can go](images/edit-find-end.png)

**SET END** moves END there and gives the sample a 10 ms [fade out](#fade-out) if it has none, so it doesn't click
where it now stops. Then [TRIM](#trim), or APPLY EDITS if it is resampled, lets go of the rest. A lower threshold
keeps more of the tail.

- Played backwards, the sample ends at START: FIND END moves START (**SET START**).
- A looped sample plays on while the key is held, so there is no end to find.
- A sample from the sampler gets END only: its fade out needs ALLOW EDITS.

### FIND RATE

**FIND RATE** looks at the frequencies of what plays: the highest one that comes up to **THRESHOLD**, in dB under the
loudest frequency, and the lowest of the sampler's rates that holds it. A rate holds frequencies up to half of it, so
content up to 6.4 kHz needs at least 12.8 kHz: the sampler's 13.2 kHz.

![FIND RATE: content up to 6.4 kHz over -50 dB, so 13.2 kHz holds it](images/edit-find-rate.png)

**SET RATE** sets [RESAMPLE](#resample) TO that rate, and the sample takes a third of the memory. It is never higher
than the original's own rate when that is one of the sampler's. A sample from the sampler needs ALLOW EDITS first.

The rate is a choice between memory and sound: the frequencies just under half the rate are dulled a little by the
resampling, and the sampler names its rates by a bandwidth of about 0.4 of the rate (16 kHz at 39.6 kHz). For a
little room, take the next rate up in RESAMPLE, or lower the threshold.

## Received samples

A sample received from the sampler, or loaded from a disk image, is marked **FROM THE SAMPLER**. It is sent back
exactly as it came, so its audio isn't edited: there are no attack, fade out, crossfade, resample or normalize
settings for it.
Its points, scan mode, direction and sound can still be changed, FIND LOOP finds a loop in it, TRIM cuts off what
doesn't play, and FIND END and FIND RATE show what it can do without.

**ALLOW EDITS** lets its audio be edited like a loaded sample's. It is then sent and saved as edited, no longer as it
came, and loses the FROM THE SAMPLER mark for good: receive it again to have the sampler's own. It asks first.

## Saving

- **SAVE WAV** saves the sample as it sounds, as a WAV file with its loop, which other programs read. Axs7 also writes
  its START, END, scan mode, direction, sound, slot and key ranges into it, which other programs skip. Loading the file
  again brings all of it back.
- **SAVE QD** saves the sample as a disk image for the sampler (`.qd`) for a Gotek or HxC floppy emulator, with its
  settings and key ranges. It is saved at the nearest sampler rate and 12 bit. On the sampler the root note and fine
  tune belong to the sample, so the first keygroup's are saved, and the other keygroups' roots go in their transpose.
  The MIDI log says what had to change. Saved images are tested by loading them in Axs7, not yet on a sampler.
- **DELETE** takes the sample out of memory and out of every program and bank (it asks first).

To save everything at once, see [Banks and memory](Banks-and-memory).

## Next

- [Programs and keygroups](Programs-and-keygroups)
- [Sound: OUT and LFO](Sound-OUT-and-LFO)
