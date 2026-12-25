# GR55Configurator

A free macOS, iPadOS, and iPhone application for editing patches for the Roland GR-55 guitar synthesizer, with first-class support for the Behringer FCB1010 MIDI foot controller. 
On Mac and iPad the app provides the full visual hardware emulation, card-based patch editor, hierarchical parameter tree, local patch library, and SysEx debugging tools. 
On iPhone it ships a focused landscape Display / Editor shell plus Tree, FCB Preset Grid, and essential Settings.

<p align="center">
  <img src="Docs/GR55Configurator_Mac_Box.png" alt="GR55Configurator UI" width="750">
</p>


## Starting the app 1st time...
**macOS may block this build** (unsigned / not notarized).

1. Open the app once (it will be blocked).
2. Go to System Settings → Privacy & Security.
3. Scroll to the security message about GR55Configurator and click Open Anyway.
4. Confirm with your password / Touch ID if prompted.

<!-- GR55_DOWNLOADS_START -->
## Downloads

| Build | macOS | Arch | Latest package |
|-------|-------|------|----------------|
| **Recommended** | 26+ | arm64 | [Latest release](https://github.com/CASouthEast/GR55ConfiguratorReleases/releases/latest) |
| **Sequoia / Intel** | 15.7+ | universal (`arm64` + `x86_64`) | [v0.8.89-x86](https://github.com/CASouthEast/GR55ConfiguratorReleases/releases/tag/v0.8.89-x86) · [DMG](https://github.com/CASouthEast/GR55ConfiguratorReleases/releases/download/v0.8.89-x86/GR55Configurator-0.8.89-x86-11853.dmg) |

### Building from source (iOS / iPadOS) - NOT AVAILABLE YET...

| Target OS | Checkout branch |
|-----------|-----------------|
| iOS / iPadOS **26+** | [`main`](https://github.com/CASouthEast/GR55ConfiguratorReleases/tree/main) |
| iOS / iPadOS **18.7+** (legacy) | [`SequoiaEra`](https://github.com/CASouthEast/GR55ConfiguratorReleases/tree/SequoiaEra) |
<!-- GR55_DOWNLOADS_END -->

## Features

### Core Capabilities

*   **Hardware Emulation (GR55 View):** Full visual emulation of the GR-55 hardware interface
    *   Interactive pedal clusters (tap, double-tap, long press gestures) with live patch-name labels from the Level‑1 patch map
    *   Expression pedal with drag interaction
    *   Digital display with LCD aesthetic, tone/effect/assign chips, and sticky hover previews (right-click / long-press can pin a View or Edit card)
    *   **Effect structure on the LCD** — STRUCTURE is shown by MFX placement: Structure 1 (parallel) puts AMP/NS/MOD on one row and MFX on the next; Structure 2 (series) puts AMP/NS/MOD/MFX on one row
    *   **Select Patch** from the LCD name — search by name, sound style, bank (`15-2`), or full label; All vs Favorites
    *   **Control assign indicators** — CTL, EXP SW, GK S1/S2, and GK VOL show effective PEDAL/GK function plus A1–A8 badges; hover (Mac) / long-press (iPad) lists linked assign targets
    *   Navigation cluster (data wheel + surrounding arrows, knobs)
    *   **Play-mode navigation** — ← / → step patch id; ↑ / ↓ change bank; data wheel scrolls continuously across patch ids (wraps within the current sound style); wheel press cycles LEAD → RHYTHM → OTHER → USER; sound-style buttons jump to **01-1** of that style
    *   **Keyboard shortcuts & MIDI learn** — remappable maps for HW controls; inactive / live / learn modes; Shift shows shortcut badges; DIN-mode icon beside OUTPUT LEVEL (Settings)
    *   LED indicators, level meters, and sound style buttons
    *   **Hardware Edit mode** — navigate Tone / Effects / Master / System menus with the same wheel/button flow as the physical unit
    *   **STRUCT tab** — interactive signal-flow diagram for structure and per-source routing; shows `[STRUCTURE: 1]` or `[STRUCTURE: 2]` and CHO/DLY/REV sends when send levels are above zero
    *   **Looper LCD** — 4-track synchronized phrase looper on the HW display (USB audio / class-compliant I/O)
        *   Open/close: tap the **PHRASE LOOP** label under pedal 3; **EXIT** returns to play. Tap **REC/PLAY/DUB** under CTL to cycle track 1 while the looper is open
        *   **Glass header bar** — IN/OUT peak meters, live 1–4 beat / BAR readout, patch **BPM** (− / tap-edit / +, locked while transport is active), metronome **CLICK**, audio I/O status badge (tap for routing inspector), gear settings, and route refresh
        *   **2×2 track cards** (rose / teal / blue / purple) with waveform + playhead; contextual **REC → DUB → PLAY** primary and **STOP / CLEAR** secondary per track; 1-bar quantized count-in before record/overdub
        *   **macOS monitoring** — Direct Monitor forced OFF during record/overdub and OUT/THRU tests (restored after) with dry USB through-monitor; loop playback always returns on USB. **iOS** keeps GR-55 Direct Monitor ON and never through-monitors live input (hardware monitors)
        *   Bind the duplex device under **Settings → Connections → Looper Audio I/O** (also via the looper gear); OUT TEST / THRU TEST live there. MIDI-learn CC under **Settings → MIDI Mapping → Looper**
    *   **WRITE screen** (Owner’s Manual p.60 style) — PAGE tabs **WRITE / EXCHANGE / INITIALIZE**; dial or patch picker for USER destination; inline rename on WRITE; **WRITE** = YES, **EXIT** = cancel back to normal Display (not Edit)
        *   WRITE: temp-area dump → rebase onto USER slot → EXECUTE / COMPLETE; name injected at Common +0x01
        *   EXCHANGE: swap two USER blots (one EXECUTE per destination), then refresh display-list and pedal labels
        *   INITIALIZE: capture-faithful “Init Patch” image written to the chosen USER slot
        *   After success, Level‑1 names (patch selector + foot-pedal labels) and LCD name stay in sync
    *   Collapsible configuration tree beside the chassis

*   **Patch Editor:** Comprehensive patch editing interface
    *   Real-time patch data from a connected GR-55
    *   Card controls for sources, effects, and assigns (on/off, levels, type pickers)
    *   **Quick actions** on cards (copy/paste, level presets)
    *   **Configurable card parameters** (Settings → Card Parameters) shared with HW hover cards
    *   Effects grid with on/off status
    *   Collapsible configuration tree with **inline edit mode** (numeric / on-off / enum editors writing over MIDI)
    *   **Snapshots** — toolbar Save / Load on the Patch Editor; stored as **Full Patch** under bank **SNAPSHOT** with a numeric id (e.g. `SNAPSHOT 01-1`); save never WRITEs a USER slot; Load applies to the temporary area only

*   **Patch Library, Search & Presets:** Local library of patches and reusable components
    *   **Configuration Library** — Browse, search, and filter saved configurations with grid/list modes, richer card headers (type/ID + name) and detail bodies, save/load/delete, favorites, and hash-based duplicate detection
    *   **Type filter** — Favorites / Full Patch then HW order: Modeling → PCM1/2 → Amp → NS → MOD → MFX → Chorus → Delay → Reverb → EQ → Assigns
    *   **Style filter** — LEAD / RHYTHM / OTHER / USER / **SNAPSHOT**
    *   **Configurations vs Hardware Patches** — Toggle between saved configurations and the searchable live name list (browse-only; apply patches via Apply to Device from a saved configuration)
    *   **Patch Search** — Hardware View Select Patch and Library search by name, sound style (LEAD/RHYTHM/OTHER/USER/SNAPSHOT), bank identifier (e.g. `15-2`), or full label, with an LRU query cache
    *   **Patch Name Map** — Factory names from JSON plus USER names via MIDI, cached to disk (24 hours); Settings → **Load USER Patches from Device** refreshes all 297 USER names
    *   **Factory Presets** — Load factory preset names and full patch details from the device with progress reporting
    *   **Auto-persist** — Patch data can be captured into the library as the device patch changes
    *   **Component Extraction** — Extract MFX, MOD, PCM 1/2, Amp, Chorus, Delay, Reverb, EQ, NS, Modeling, Assigns (with auto-generated descriptions) when loading/importing presets
    *   **Rebuild Library from SysEx** — Offline reparse of stored SysEx into JSON + component catalog without reloading from the device
    *   **Compare** — Always show Current Device + the open library item; optionally add a **Second Library** column; synced expand/collapse; **Difference Summary** of differing leaves; with three columns, pick which pair drives highlights/summary. Assign components focus the selected slot on the library side while Current keeps Assign 1–8
    *   **Select / Active (full patches)** — Audition a compare column onto the GR-55 temporary area; **Active** marks what is sounding; Current stays a frozen snapshot of the working current; **Select Current** restores it. Leaving compare does **not** restore the device (so Applied changes remain for HW WRITE or further Applies)
    *   **Apply to Device** — Push a saved component into the live temporary patch (only while Current is Active — not onto an auditioned library full patch)
    *   **Version History** — Optional snapshots per configuration with restore (toggle in Settings)
    *   **Import/Export** — JSON, ZIP, and SysEx recovery dumps; after file pick, choose destination: Load into current / Save as SNAPSHOT / Overwrite USER in Library; identical hashes are refused on SNAPSHOT save; Copy creates a SNAPSHOT-bank item with reference linkage
    *   **CloudKit Sharing** — Share UI stub / infrastructure present; CloudKit path currently disabled

*   **Hierarchical TreeView:** Complete patch structure visualization (Patch Editor, Hardware View, Library detail)
    *   Top-level roots **Tone / Effect / Master / System** (built from the HW menu + SharedParamCatalog)
    *   Expandable/collapsible navigation; foldable pane with persistent preference
    *   View Only / Editing toggle with type-specific inline editors (live trees only; library browse is read-only)
    *   Visual status indicators and monospaced value display
    *   Library compare mode with variance highlighting
    *   **Stored vs sounding:** Tree and HW Edit show **stored** switch bits; Patch Editor cards / STRUCT / LEDs may overlay sounding state (CTL/EXP TONE SW) so the UI matches what is actually sounding

*   **Unified Parameter Catalog:** Shared parameter definitions drive hardware edit menus, tree editors, patch cards, and hover cards from one source of truth

*   **Sound Source Configuration:** COSM Guitar/Bass modeling, two PCM synth tones (TVF/TVA/pitch/LFO/string levels/portamento), and Normal Guitar Pickup routing

*   **Effects Editing:** Pre-amp / amp sim, MOD (14 types), MFX (20 types), Delay, Reverb, Chorus, EQ, Noise Suppressor

*   **Control Assignments:** 8 Assign controllers, CTL, Expression, GK volume and switches
    *   **Readable assign targets & values** — assign Target names and Target Min/Max show human-meaningful content (option names, dB offsets, pan L/C/R, named pickup alternatives) instead of raw numbers
    *   **Single shared resolution path** — Patch Editor, Tree view, and Hardware view show character-for-character identical target names and readable values
    *   **Context-dependent targets** — targets whose value scope depends on current patch state resolve against live context (e.g. MOD/MFX type sub-lists, Modeling pickup selection)
    *   **Hierarchical (area-first) target picker** — browse targets by area or select directly

*   **MIDI Integration:** Real-time device communication, SysEx parse/encode, patch request/transmission, system parameters; on iPhone/iPad, a custom Bluetooth MIDI browser for WIDI / BLE MIDI
    *   Bulk USER WRITE helpers follow capture-faithful DT1 + EXECUTE/`COMPLET` sequencing
    *   **MIDI map transfer** — Mac/iPad export of HW MIDI controller bindings can embed the current **FCB1010 setup** for iPhone import

*   **FCB1010 Foot Controller:** Separate device with its own tabs, MIDI ports, SwiftData store, SysEx dump codec (Behringer factory firmware), global settings, 10×10 banks/presets, Preset Grid editor, local library with version history, and `.syx` / native / UnO ControlCenter **`.lgp`** import/export. Editor-only preset **name/comment** annotations are remembered by device-parameter fingerprint and restored after retrieve/import when those parameters still match
    *   **Live →GR** — When Live mode is on, presets marked →GR forward Program Change to the GR-55 on its PATCH CH (device PC RX SWITCH must be ON)
    *   **RX PC MAP picker** — From Banks & Presets / Preset Grid, pick a Guitar RX PC MAP entry to fill PC1 (and CC1 when MAP SELECT is PRG), enable →GR, and set name/comment from the map
    *   **iPhone** — Preset Grid tab + Settings retrieve/write; full FCB Library / Global Settings UI remain Mac/iPad

*   **Help:** In-app Help tab summarizing functionality by sidebar area

*   **Developer Tools (optional sidebar):** Patch SysEx Debug, System SysEx Debug, and Assign Catalog Map — toggle visibility under **Settings → Miscellaneous**

*   **Assign Catalog Map Maintenance (optional sidebar):** A review surface for the committed assign Target → Catalog mapping. Browse/filter by Target_Key, name, area, and match status; search the full catalog; apply a match; validate; and save back

### Accessibility & User Experience

*   VoiceOver / Dynamic Type / appearance support on primary hardware and navigation surfaces
*   GR55 View hover (macOS) / press-and-hold (iPad) overlays for tone, effect, and assign cards
*   Status bar, responsive scaling, smooth animations
*   Sidebar Text / Icons density toggle (Mac / iPad)
*   iPhone: tap-only chrome controls (slides across EDIT/EXIT ignored), pinch-zoom LCD, landscape-safe keyboards for FCB and Select Patch

### iPhone (minimal shell)

*   **Liquid-glass bottom tabs** — Display · Editor · Tree · FCB Grid; Settings via the gear; tab bar minimizes on scroll for Tree/FCB
*   **Display (landscape)** — Scaled HW LCD with vertical chrome **MIDI · EDIT · EXIT · WRITE**; Select Patch (keyboard stays folded until you tap Search); pinch-to-zoom LCD; rotate hint in portrait
*   **Editor (landscape)** — Full-bleed Edit LCD, PAGE ◀/▶, mod-wheel, EXIT / WRITE; edit session starts only while the Editor tab is selected (rotation does not steal Display into edit)
*   **Tree** — Configuration tree in portrait or landscape
*   **FCB Preset Grid** — Same grid as Mac/iPad; retrieves a device dump on first visit; compact numeric pad for PC/CC/Note/SW; name/comment use the system keyboard in portrait only (landscape uses Paste / Clear / Done — no QWERTY)
*   **Settings** — GR-55 MIDI in/out + Bluetooth MIDI (WIDI), Load USER Patches, FCB ports + retrieve/write, MIDI controller input, import of a Mac/iPad **MIDI map + embedded FCB setup** (`HWMIDIMapDocument` v2)
*   **Not on iPhone (yet)** — Full GR55 chassis, Patch Editor cards, Library, Looper, Help, Assign Catalog Map, SysEx Debug, FCB Library / full FCB suite


## Technology

*   **Swift 6.0+** with strict concurrency checking
*   **SwiftUI**
*   **macOS 26.0+** / **iPadOS 26.0+** / **iOS 26.0+** (app target deployment currently **26.6**; iPhone + iPad device family)
*   **Xcode 26.0+** (file-system synchronized groups)
*   **SwiftData** for local persistence (separate stores for GR-55 and FCB1010)
*   **Combine** for reactive MIDI → UI updates
*   **CoreBluetooth** (iPhone / iPad) for BLE MIDI when Apple’s system browser is unsuitable

### Documentation (`Docs/`)

*   SysEx docs, address maps, and related reference material.

## Current Functionality

### Main Views (Mac / iPad sidebar)

1. **GR55 View** — Hardware emulation with play-mode navigation, STRUCT Edit tab, WRITE/EXCHANGE/INITIALIZE, 4-track Looper LCD, Select Patch, control-assign indicators, keyboard/MIDI learn, hover cards, and optional tree
2. **Patch Editor** — Card UI + foldable editable tree for the live patch; toolbar Snapshot Save/Load
3. **Library** — Saved configurations, hardware patch list, three-way compare with Select/Active audition, version history, import destination chooser, Rebuild from SysEx, components
4. **Settings** — Tabbed: **Connections** (GR-55 MIDI, controller input, Looper duplex I/O on macOS, Load USER Patches, FCB→GR inbound channel filter), **Card Parameters**, **MIDI Mapping** (learn/live map + listen channel filter; export may embed FCB setup for iPhone), **Keyboard Shortcuts**, **Miscellaneous** (version history, SysEx debug + Assign Catalog Map show/hide)
5. **Help** — In-app functionality summary (kept in sync with this README’s user-facing features)
6. **Assign Catalog Map** (optional) — Review, edit, validate, and save the assign Target → Catalog mapping
7. **Patch / System SysEx Debug** (optional) — Message inspection
8. **FCB1010** — Global Settings (Live →GR), Banks & Presets / Preset Grid (RX PC MAP), FCB Library (`.syx` / `.lgp`), Device

### Main Views (iPhone tabs)

1. **Display** — Landscape LCD + MIDI/EDIT/EXIT/WRITE
2. **Editor** — Landscape Edit LCD + PAGE / mod-wheel / EXIT / WRITE
3. **Tree** — Configuration tree
4. **FCB** — Preset Grid (startup retrieve)
5. **Settings** (sheet) — MIDI / FCB / controller / map+FCB import / USER names / FCB write

### Parsing Capabilities

Enhanced SysEx parser with 7-bit unpacking for general, modeling, PCM, amp/MOD/NS, MFX, chorus/delay/reverb/EQ, assigns, CTL/EXP/GK, and system parameters. Assign targets and their Min/Max values resolve to readable display strings via the shared parameter catalog.

### Architecture Highlights

*   Swift 6 strict concurrency (`@MainActor` / `Sendable`)
*   JSON-driven field types and address maps
*   Shared parameter catalog for HW edit, tree, and cards
*   Single assign target/value resolution path across Patch Editor, Tree, and Hardware View
*   USER-slot WRITE / EXCHANGE / INITIALIZE with capture-faithful DT1 + EXECUTE/COMPLETE sequencing
*   Separate SwiftData stores for GR-55 library vs FCB1010

## GitHub

Repository: https://github.com/CASouthEast/GR55ConfiguratorReleases

Issue reporting: https://github.com/CASouthEast/GR55ConfiguratorReleases/issues/new/choose

Public project: https://github.com/users/CASouthEast/projects/2

# Disclaimer

This application is an independent, software project intended to provide editing and management capabilities for Roland GR-55 guitar synthesizer patches.

It is not affiliated with, endorsed by, sponsored by, or supported by Roland Corporation.

Roland and GR-55 are trademarks of Roland Corporation. All trademarks and product names belong to their respective owners.

# Warranty and Liability

This software is provided “AS IS”, without warranties of any kind, express or implied.

The developer makes no guarantees regarding the accuracy, reliability, compatibility or suitability of the software for any particular purpose.

Use of this application is entirely at your own risk. In particular:

* Always maintain backups of your original patches before editing or transferring data.
* The developer cannot guarantee that patch data will be transferred or interpreted correctly.
* The developer accepts no responsibility for lost, corrupted or modified patch data, equipment malfunction or other damage resulting from use of this application, to the extent permitted by applicable law.

# Compatibility

Compatibility with specific hardware, firmware versions, operating system versions and MIDI interfaces is not guaranteed.

This application is developed independently and is not an official Roland product.

# Intellectual Property

All Roland trademarks, product names, hardware designs and proprietary materials remain the property of their respective owners.

This project does not claim ownership of any Roland intellectual property.

Unless explicitly stated otherwise, no Roland proprietary software, copyrighted factory content or other proprietary materials are distributed with this project.


# Licensing

The publicly released source code is distributed under the MIT License.

The MIT License applies only to the source files explicitly included in the public source distribution. It does not automatically apply to unpublished source code, separately distributed binaries, trademarks or third-party components.

The application is made available free of charge.


# Contributions

Contributions, suggestions and bug reports are welcome.

Contributions to the public source distribution are subject to the MIT License.

Access to additional private development repositories is granted separately and does not imply public access or redistribution rights to unpublished source code.


# Project Status

This is an independently maintained project developed for the GR-55 user community.

There is no commercial relationship with Roland Corporation.
