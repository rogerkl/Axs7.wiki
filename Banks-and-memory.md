# Banks and memory

## Banks

A **bank** is what the sampler holds at once: its **32 programs** and **which sample is in each of its slots**. The app
can have any number of banks, so it can keep several of the sampler's setups: one for each song, for example. The
samples are in memory, shared by all the banks.

The BANK view shows the current bank:

![The BANK view](images/bank-view.png)

- **BANK** picks the bank, and the field next to it is its name. **NEW BANK** adds an empty one, **DELETE BANK**
  deletes the current one with its programs and slots (the samples stay in memory).
- **The slots**, S01 to S06 here (as many as SLOTS in the MIDI view), are the sampler's slots: which sample is in each.
  Click a slot's number to make it the slot RECEIVE and SEND use; it is highlighted.
- **The programs**, P01 to P32, are on the right, with how many keygroups each has. Click one to make it the current
  program.

Other ways to change banks are **BANK ▶** on the panel, BANK in the PROGRAM view, and MIDI bank select (controller 0).
With more than one bank, the display shows the bank before the program: `B2 P01`.

### Slots and key ranges

On the sampler, key ranges belong to the slot: a sample loaded into a slot plays in the programs where the slot had a
key range. The bank works the same way:

- **RECEIVE** puts the received sample in its slot, and its key ranges in the bank's programs of the same numbers, so
  the bank is as the sampler is.
- **SEND** puts the sample in the slot and sends its key ranges from the bank's programs.
- **Picking a sample for a slot** in the BANK view gives it the slot's key ranges, as when the sampler loads a sample
  without programs. Picking NONE empties the slot, and the key ranges stay with the sample that was there.
- **Loading a file** puts it in a slot as the sampler loads a disk, see [Loading samples](Loading-samples#load-settings).

## Receiving and sending a whole bank

**RECEIVE BANK** receives every slot of the sampler into the current bank, each as RECEIVE does it, with its settings
and key ranges. A slot whose sample is in no program on the sampler isn't received, and is emptied in the bank. An
empty slot on the sampler is like that: it has a short test tone in no program.

![The bank after RECEIVE BANK](images/receive-bank.png)

The MIDI log says what happened with each slot:

![The MIDI log after RECEIVE BANK](images/receive-bank-log.png)

**SEND BANK** sends the bank's samples to their slots on the sampler, each as SEND does it, with its settings and key
ranges. It asks first, as it replaces what is on the sampler. Slots with no sample in the bank are left as they are
on the sampler.

A slot that fails is logged and passed over, and the rest go on. Press the button again, or RECEIVE or SEND, to stop.
Each slot takes about 30 seconds, so 16 slots take about 8 minutes.

### Backing up the sampler

1. **NEW BANK**, and give it a name.
2. **RECEIVE BANK**.
3. **SAVE MEMORY**, to keep it in a file as well.

To put it back on the sampler later, select the bank and press **SEND BANK**.

## Memory

Everything you load or receive is kept **in the browser** between visits: the samples, the banks and the settings.
The SAMPLES, BANKS and MEMORY figures in the BANK view show how much there is, as does the plate to the left of the
keyboard.

Browser storage isn't a backup. Clearing the browser's site data deletes it, and a private window doesn't keep it.
Save memory files to keep your work, and to move it to another computer or browser.

### Memory files

- **SAVE MEMORY** (or **SAVE** on the panel) saves everything as one zip file, `axs7-memory-<date and time>.zip`.
- **LOAD MEMORY** (or **LOAD** on the panel) loads a memory file. It **replaces** what is in memory.
- **CLEAR MEMORY** deletes all samples and banks from memory, after asking. Save first to keep them.

A memory file has:

- `memory.json`: the banks, their programs and slots, and each sample's settings and edits
- every sample as a WAV file with its loop, as it sounds
- `originals/`: the original of each edited sample, so editing goes on from it after loading (see
  [Editing samples](Editing-samples#edits-that-lose-nothing))

Since the samples are plain WAV files, other programs can use them too. Bank files from versions before banks
(`bank.json`) load as well, their programs put into banks 32 at a time.

To save a single sample, use SAVE WAV or SAVE QD in the SAMPLE view, see [Editing samples](Editing-samples#saving).

## Don't leave during a transfer

Receiving sets START and END on the sampler for the transfer and puts them back after. Closing or reloading the page in
the middle would leave them changed on the sampler, so the browser asks first while a transfer is running.
