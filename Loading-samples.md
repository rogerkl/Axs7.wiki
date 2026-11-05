# Loading samples

Samples can be loaded from files, with or without a sampler connected.

## Loading files

Press **LOAD FILE** on the panel, or **LOAD WAV / QD** in the SAMPLE view, and pick one or more files. These load:

- **WAV files**, with the loop from the file if it has one (the `smpl` chunk other programs write). A WAV file saved
  from Axs7 also brings back its START and END, scan mode, sound, and its slot and key ranges.
- **Other audio files** the browser can read, such as MP3, OGG or FLAC.
- **The sampler's QuickDisk images** (`.qd`), as the HxC floppy emulator and FlashFloppy on a Gotek use them. A
  disk holds one sample with its settings: it loads with its points, scan mode, rate, sound and key ranges, marked
  FROM THE SAMPLER, just as if it had been received.
- **S612 disk images** (`.qd`). The S612 has no programs, so as the sampler does, Axs7 gives its sample a program of
  its own, keys C1 to C6. Its start, end and loop aren't read yet, so it loads as a one shot of the whole memory.

![The load settings and the samples in memory](images/load-list.png)

## Load settings

The three settings next to the button decide what happens to a loaded file.

**RATE ON LOAD**

- **SAMPLER** (the default) resamples a file to the nearest of the sampler's rates, so it plays the same here and on
  the sampler.
- **KEEP** keeps the file's own rate. It is resampled when sent.

A loaded file is also **normalized**: the part between START and END brought to full level. Both are edits that can be
changed or undone later, see [Editing samples](Editing-samples). A WAV file saved from Axs7 and a disk image load as
they were, without these.

**LOAD SLOT**: which slot of the current bank the sample goes in, as when the sampler loads a disk.

- **FILE**: the slot it was saved from. A WAV file saved from Axs7 knows its slot, other files don't, and then the first
  free slot is used.
- **1, 2, 3 …**: that slot. With several files, the next ones go in the slots after it.
- **OFF**: in no slot, only into memory.

**LOAD PROG**: which programs get the file's key ranges, as on the sampler.

- **ALL** (the sampler's Pall): all the programs the file has key ranges for.
- **P1 … P32**: only that program, and only if the file has a key range in it. A sample in P1 and P3, loaded with P2,
  changes no program.
- **NONE** (the sampler's P\*\*): no program.

As on the sampler, key ranges belong to the slot: when a file goes in a slot that already has a sample, the programs
it isn't loaded into keep the slot's key ranges, now playing the new sample. A plain file, with no key ranges of its
own, takes over all of the slot's key ranges.

A sample that ends up in no program is put in the current program across the whole keyboard if that program is
empty, so you can play it right away. Otherwise use **ADD TO PROGRAM**, see
[Programs and keygroups](Programs-and-keygroups).

The MIDI log says where each file went:

```
STRINGS.wav: in slot 2 of BANK 1, in no program
E PIANO.wav: in slot 3 of BANK 1, in no program
PAD TAKE.wav: in no slot of BANK 1, in no program
```

## The sample list

The list shows every sample in memory, shared by all banks. Click one to select it for editing.

| Column | |
|---|---|
| **RATE** | The sample rate. `44.1K!` means it isn't one of the sampler's rates: it will be resampled when sent. |
| **LENGTH** | The part that plays, START to END. `1.70S!` means the sampler can't take it whole. See [Editing samples](Editing-samples). |
| **LOOP** | The scan mode: ONE (one shot), LOOP, ALT (alternating) or DRUM (drum trigger). ◀ in front means it plays in reverse. |

There is no limit like the sampler's memory: only the browser's.

## Next

- [Editing samples](Editing-samples)
- [Programs and keygroups](Programs-and-keygroups)
