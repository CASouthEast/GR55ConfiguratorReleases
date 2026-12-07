## What's New (since 0.8.85)

### Library
- **Type filter order** — Chips follow the HW Display: Modeling → PCM1/2 → Amp → NS → MOD → MFX → Chorus → Delay → Reverb → EQ → Assigns.
- **Style filter** — Added **SNAPSHOT** alongside LEAD / RHYTHM / OTHER / USER.
- **Snapshots** — Stored as **Full Patch** under bank SNAPSHOT with a numeric id (e.g. `SNAPSHOT 01-1`). Legacy Snapshot-category rows migrate once. Patch Editor Save/Load moved to the toolbar (popover dialogs); save never USER WRITEs; load applies to the temporary area only.
- **Import destination chooser** — After picking a file, choose Load into current patch, Save as SNAPSHOT, or Overwrite a USER slot in the Library (no silent new Library IDs). Identical parameter hashes are refused on SNAPSHOT save.
- **Copy / Duplicate** — Creates a SNAPSHOT-bank item with a numeric id and reference linkage when the source has a slot.
- **Assigns compare** — Library side focuses the selected Assign slot; Current Device keeps Assign 1–8. Apply still offers the 1–8 destination picker.

### Settings
- **Tabbed layout** — Connections · Card Parameters · MIDI Mapping · Keyboard Shortcuts · Miscellaneous.
- **Assign Catalog Map** — Optional sidebar entry; show/hide under Miscellaneous (same pattern as SysEx Debug).
- **MIDI channel filters** — Listen/learn channel (Omni or Ch 1–16) on MIDI Mapping; FCB → GR inbound channel filter on Connections. Looper Audio I/O remains a single duplex bind.

### Help / docs
- In-app Help and README updated for Snapshots, Library import, Assign compare, and Settings tabs.


## What's New (since 0.8.84)

### Looper
- **Sample-exact sync & 4-bar timing** — Replaced player-node scheduling with a sample-exact render clock and host-timestamp input alignment:
  - `4, 3, 2, 1` countdown starts exactly one bar ahead of record/overdub and locks cleanly to the beat grid.
  - Recording always completes full bars (4/4 default, with groundwork for future rhythms) and keeps steady tempo across loop repeats.
  - All 4 tracks stay phase-locked in Record, Dub, and Play; Play waits for bar start (and Loop 1's starting point for tracks 2–4), and stopping Loop 1 stops all 4 tracks.
- **Unity capture & Output Level knob** — Fixed multi-channel USB input folding (no +6 dB channel summing when channels 1–2 carry signal) and connected the **OUTPUT LEVEL** knob exclusively to the looper's overall output level (no MIDI/SysEx sent).
- **Click output routing** — Configure **Click Device** (macOS) and **Click Channel** (macOS/iOS when multiple output channels are available) in Looper Settings to send the click to a separate device or channel in sync with the looper.
- **MIDI Learn & view gating** — Added MIDI Learn for Looper 1–4 (`REC/PLAY/DUB`, `STOP`, `CLEAR`) and **Click On/Off** in both the looper UI and MIDI Controller Settings. **PHRASE LOOP** (under Foot Switch 3) shares the Loop 1 `REC/PLAY/DUB` MIDI binding when on the normal Play display to open the looper view without starting recording; all other looper MIDI commands are disabled outside the looper view.
- **Light-mode contrast & bar/beat markers** — High-contrast waveform wells, perceptual waveform scaling, clearer `CLEAR` button contrast in Light Mode, and bar/beat markers inside each loop's waveform view.


## What's New (since 0.8.83)

### Library
- **Snapshots in Library** — Save/load the working-patch clipboard from the Patch Editor into Library category **Snapshot**. Save does **not** WRITE a USER slot; Load goes to the temporary area. Older editor snapshots migrate automatically once.

### Patch editing consistency
- **Assign Min/Max labels** match across Patch Editor, Tree, Hardware hover, closed Assign cards, and HW Edit LCD.
- **Tree edits** for catalog parameters write to the device immediately (same timing as cards and HW Edit).
- **Stored vs sounding switches** — Tree and HW Edit show stored switch bits; cards, STRUCTURE, and LEDs may show what is actually sounding when CTL/EXP TONE SW overlays apply. This is intentional.

### Hardware Edit
- Tap Edit / WRITE tabs and menu rows to navigate.
- Drag sideways on a selected value to scrub like the data wheel.

### Looper (still alpha)
- Better recovery when USB audio reconfigures, the input tap goes silent, or recording stalls mid-session.
- Prefer **GR-55 USB** under Settings → Looper Audio I/O.

### App
- Short branded launch splash showing the build version.

### Tester note
If Tree switch values disagree with card LEDs, check CTL/EXP TONE SW overlays before filing a bug.
