# Sound: OUT and LFO

As on the sampler, each **sample** has its own sound settings: level, filter, release and vibrato. Every program that
plays the sample sounds the same with it. They are set in the **OUT** and **LFO** views, for the selected sample.
**SAMPLE** at the top picks another sample, as the sampler's SAMPLE button does.

The values are 0–99, as on the sampler. The display shows what a value means (a frequency, a time, cents) next to it.

A sample received from the sampler, or loaded from a disk image, comes with the sampler's settings, and SEND sends
them back. A sample dump alone doesn't carry them: the sample parameter messages do, see
[Connecting the sampler](Connecting-the-sampler).

## OUT

![The OUT view](images/out-view.png)

| Parameter | |
|---|---|
| **LEVEL** | The sample's level. |
| **VEL LEVEL** | How much velocity changes the level: 0 plays every note equally loud. |
| **FILTER** | A lowpass filter's cutoff, without resonance, as on the sampler. 99 is open. |
| **VEL FILTER** | How much velocity raises the cutoff: harder notes are brighter, up to 6 octaves at 99. |
| **RELEASE** | How long the sound dies away after the key is let go, up to 10 s. Only for looping and alternating samples: a one shot stops when the key is let go, and a drum trigger plays to its end. |
| **VEL RELEASE** | How much velocity shortens the release. At 99 a hard note has no release and a soft note all of it, as on the sampler. |

There is no attack setting and no filter envelope, as on the sampler. An attack can be rendered into the sample, see
[Editing samples](Editing-samples#attack).

## LFO

![The LFO view](images/lfo-view.png)

The LFO adds vibrato.

| Parameter | |
|---|---|
| **SPEED** | 0.5 to 20 Hz. |
| **DEPTH** | How deep, up to a semitone either way. |
| **DELAY** | How long after the key goes down the vibrato starts, up to 4 s. |
| **PRESSURE** | The sampler's pressure sensitivity: how deep the vibrato from MIDI aftertouch is at full pressure. |

The **modulation wheel** adds vibrato too, at the sample's speed. **Aftertouch** from a MIDI keyboard, channel or
polyphonic, adds vibrato as deep as PRESSURE, at once, without the delay. **AFTERTOUCH IN** shows what your keyboard
sends, to check that it sends aftertouch at all. The X7000's own keyboard doesn't.

## Next

- [Banks and memory](Banks-and-memory)
