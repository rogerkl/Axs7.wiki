# Getting started

## Opening the app

Open **https://rogerkl.github.io/Axs7/** in **Chrome or Edge**. Both have Web MIDI with system exclusive messages,
which the transfers need. The app keeps what you load or receive in the browser between visits (see
[Banks and memory](Banks-and-memory)).

It opens with only the front panel and the keyboard, for playing:

![The app as it opens, for playing](images/play-view.png)

The six buttons under **SAMPLE, OUT, LFO, PROGRAM, MIDI, BANK** each open a view below the panel, with its LED lit.
Pressing the lit one again closes the view, back to only playing.

Browsers don't allow sound before you touch the page, so the display says `PLAY A KEY TO START` at first. Any click
or key press starts the audio.

## The front panel

![The front panel](images/panel.png)

From left to right:

| Part | What it does |
|---|---|
| **PITCH**, **MOD**, **VOLUME** | Pitch bend, modulation (vibrato at the sample's LFO speed) and the overall volume. MIDI pitch bend and modulation move them too. |
| **Display** | Line 1 shows the sample with its slot (`S02 STRINGS`) in the SAMPLE, OUT and LFO views, or the program (`P01 ORGAN BASS`, with `B2` in front when there is more than one bank) in the others and with no view open. Line 2 shows the selected parameter and its value, or what just happened (`RECEIVED SLOT 1`). |
| **DATA** | The data knob: turn it to change the selected parameter. |
| **PROG ◀ / PROG ▶** | The previous or next program, P1 to P32. |
| **BANK ▶** | The next bank. |
| **LOAD FILE** | Load WAV, audio or disk image files, see [Loading samples](Loading-samples). |
| **PLAY SMP** | Hold to play the selected sample at its own pitch. |
| **PANIC** | Stop all sound. |
| **SLOT ▲▼** | The sampler slot RECEIVE gets, into the same slot of the current bank. |
| **RECEIVE / SEND** | Receive the sample in that slot from the sampler, or send the selected sample to its own slot. The LED is lit while a transfer runs, and pressing the button again stops it. See [Receiving samples](Receiving-samples) and [Sending samples](Sending-samples). |
| **SAVE / LOAD** | Save the whole memory to a file, or load one, see [Banks and memory](Banks-and-memory). |
| **SAMPLE, OUT, LFO, PROGRAM, MIDI, BANK** | Open the six views below the panel. The lit one again closes its view. |

The views:

- **SAMPLE**: the samples in memory, loading, and editing the selected sample. See [Loading samples](Loading-samples)
  and [Editing samples](Editing-samples).
- **OUT** and **LFO**: the selected sample's sound. See [Sound: OUT and LFO](Sound-OUT-and-LFO).
- **PROGRAM**: the current program's keygroups. See [Programs and keygroups](Programs-and-keygroups).
- **MIDI**: MIDI ports, transfer settings and the MIDI log. See [Connecting the sampler](Connecting-the-sampler).
- **BANK**: banks, the sampler's slots, and saving and loading memory. See [Banks and memory](Banks-and-memory).

## Changing values

Values work as on the sampler: select a parameter by clicking it (its label lights up, and the display shows it),
then change it with any of these:

- the **DATA** knob
- the mouse wheel over the value
- dragging the value up or down
- the **arrow keys**, with **Shift** (or Page Up and Page Down) for bigger steps
- a **double click**, to type the value. Notes can be typed as names, like `F#2`.

Values are 0–99 where the sampler has them that way. Notes are named as on the sampler, where C3 is MIDI note 60.

## Playing

![The keyboard](images/keyboard.png)

The current program plays from:

- the **on-screen keyboard**
- the **computer keyboard**: the keys `A W S E D F T G Y H U J K O L P` play, as a piano keyboard, and `Z` and `X`
  move them an octave down or up. KEYS on the plate to the left shows the range they play.
- a **MIDI keyboard** on the MIDI input, including the X7000's own keyboard. MIDI program change selects the program,
  and bank select (controller 0) the bank.

The bars above the keys show the keygroups of the program. Click a bar to select its keygroup in the PROGRAM view, or
drag it to change its key range (see [Programs and keygroups](Programs-and-keygroups#on-the-keyboard)). The plate
shows how many samples are in memory and how much space they take, and how many voices are playing.

## Next

- With the sampler: [Connecting the sampler](Connecting-the-sampler)
- Without one: [Loading samples](Loading-samples)
