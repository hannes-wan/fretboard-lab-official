# Fretboard Lab — Guitar Chord Voicings, DADGAD Chords & Progression Builder

<div align="center">

<h3>Find playable guitar chord voicings in E Standard, DADGAD, and Open D — filter out barres or stretches, compare smooth voice leading, and hear progressions offline.</h3>

![Community Edition — Free Core App](https://img.shields.io/badge/Community_Edition-Free_Core_App-10b981?style=for-the-badge)
![Native Rust — Offline Desktop](https://img.shields.io/badge/Engine-Native_Rust_%E2%80%A2_Offline-8b5cf6?style=for-the-badge)
![Standard + DADGAD + Open D Tunings](https://img.shields.io/badge/Tunings-Standard_%2B_DADGAD_%2B_Open_D-2563eb?style=for-the-badge)
![No-Barre + Reach + Capo Filters](https://img.shields.io/badge/Filters-No--Barre_%2B_Reach_%2B_Capo-d97706?style=for-the-badge)
![Roman Numeral + Arpeggio + Strum Playback](https://img.shields.io/badge/Playback-Arpeggio_%2B_Strum_%2B_Keys-0f766e?style=for-the-badge)
![SVG + HTML + WAV + MIDI Export](https://img.shields.io/badge/Pro_Export-SVG_%2B_HTML_%2B_WAV_%2B_MIDI-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/fretboard-lab/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/fretboard-lab/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/fretboard-lab/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/fretboard-lab/download/)

**[Download Community Edition](https://hannes-software.com/fretboard-lab/download/)** · [Watch demo](https://hannes-software.com/watch/fretboard-lab/) · **[Listen to Audio Samples](https://hannes-software.com/fretboard-lab/#media-samples)** · **[Try Chord Namer Online](https://hannes-software.com/tools/guitar-chord-generator/)**

[Why Fretboard Lab](#why-fretboard-lab) · [Comparison](#how-fretboard-lab-compares) · [ASCII Fretboard](#visual-voicing-flow--fretboard-grids) · [DADGAD Cookbook](#open-d-tuning-vs-dadgad--playable-dadgad-chord-cookbook) · [Voice Leading](#voice-leading--roman-numeral-progression-playbook) · [Editions](#community-edition-vs-optional-licensed-scope) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Fretboard Lab desktop workbench comparing Gmaj7 guitar chord voicings in standard tuning with fretboard positions and progression playback.](https://images.hannes-software.com/assets/fretboard-lab/screenshots/workbench-overview-f5ba138f8e.webp)

<sub><strong>Fretboard Lab workbench</strong> in <strong>E Standard</strong> — inspecting <strong>Gmaj7</strong> (<code>3 2 0 0 0 2</code> · 3 open strings · 1-fret span) across 598 playable voicings with <strong>Prefer open strings</strong>, <strong>Barres</strong>, and <strong>4 fret reach</strong> filters.</sub>

</div>

---

> [!TIP]
> **Hear how one lifted finger turns C into Cmaj7 in 5 seconds:** Open **Fretboard Lab**, keep **Tuning** on **E Standard** and **Capo** at `0`, add open **C** (`x 3 2 0 1 0`) and **Cmaj7** (`x 3 2 0 0 0`) to the progression, then switch playback to **Arpeggio**. You will hear the second string drop one half step from `C` to the open `B`. Add `x 3 2 0 0 3` right after it to hear the top note lift from `E` to `G` while the open `B` keeps ringing — or [audition both shapes right now in the browser chord bench](https://hannes-software.com/fretboard-lab/#chord-bench).

---

## Why Fretboard Lab?

Guitarists searching for **guitar chord voicings**, **DADGAD chords**, or a dependable **guitar chord builder** usually hit the same three frustrations: browser chord dictionaries dump dozens of physically awkward five-fret stretches without letting you rule out barres, standard-tuning chord charts stop making sense the second you tune down to **DADGAD** or **Open D**, and static chord books never let you hear whether four voicings actually connect smoothly on the top string.

**Fretboard Lab** turns chord theory directly into playable shapes on your real neck:

- **Search by chord symbol or Roman numeral in any tuning:** Type `Am7`, `Cmaj7/E`, `Dm9`, or `G13` — or select a key and click **I**, **IV**, **V**, or **vi** in Progression Mode. Every voicing recalculates live for **E Standard**, **Drop D**, **DADGAD**, **Open D**, **Open G**, and other alternate tunings plus any **Capo** fret.
- **Ergonomic playability filters that fit your actual hand:** Limit maximum **fret reach**, lock results to a chosen neck region (**Whole neck** or a narrow fret window), enable **Prefer open strings**, or toggle **Barres** off so every finger sits cleanly on one string.
- **Hear voice leading before you memorize a grip:** Audition any single string from the computer keyboard (improved in `v0.2.4` alongside wider low-fret click targets), then play your whole sequence as **Arpeggio** (to track the top melody note and bass line) or **Strum** (to hear open-string resonance).
- **Compare voicing paths side by side:** Use **Compare fingerings** to toggle between **Hear current fingerings** and **Hear suggested fingerings**, keeping your original sequence intact until you explicitly choose **Use suggested fingerings**.
- **Native Rust offline desktop workbench — zero browser lag or account:** Runs locally on Windows, macOS (Apple Silicon & Intel), and Linux without Electron, WebView overhead, or cloud login. Explore, filter, and audition unlimited progressions free in **Community Edition**; export crisp **SVG** diagrams, printable **HTML** practice sheets, **WAV** audio, and **MIDI** when you need rehearsal handouts.

---

## How Fretboard Lab Compares

Choosing between a web chord finder, a tab portal, a full tablature editor, and a backing-band player depends on what you need at the guitar stand. Here is how **Fretboard Lab** compares against common alternatives:

| Tool | Offline App | Playable Voicing Solver | DADGAD / Open D + Capo | No-Barre / Reach Filters | Roman Numeral Voice Leading | Printable SVG / HTML Handouts | Account |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Fretboard Lab** | ✅ Native | ✅ Live | ✅ Full Recalc | ✅ Dedicated | ✅ Arpeggio & Strum | ✅ Pro Export | ✅ None |
| **Oolimo** | ❌ Web / Mobile | ✅ Strong | ⚠️ Limited | ⚠️ Partial | ❌ Single Chord | ❌ No SVG/HTML | ✅ None |
| **Ultimate Guitar** | ⚠️ Web / App | ❌ Static Tabs | ⚠️ Song-Dependent | ❌ No | ❌ No | ⚠️ Print Tabs | ❌ Account |
| **Guitar Pro** | ✅ Native | ⚠️ Manual Lookup | ✅ Tab Tunings | ❌ No | ⚠️ Tab Entry | ✅ Score Print | ⚠️ Commercial |
| **iReal Pro** | ⚠️ Mobile / Mac | ⚠️ Basic Diagrams | ❌ Standard Only | ❌ No | ✅ Backing Charts | ⚠️ Lead Sheets | ⚠️ Commercial |
| **Chordify** | ❌ Web / App | ❌ Audio Chords | ❌ Standard Only | ❌ No | ❌ Audio Sync | ❌ No | ❌ Account |

> [!NOTE]
> **Honest scope boundary:** Fretboard Lab is a dedicated **guitar chord voicing, alternate-tuning, and progression-planning workbench**. It is **not** a multi-track GPX/tablature editor, **not** an audio-to-chord stem detector, and **not** a full bass-and-drums backing band engine. Want a chord-chart backing band with live drums and bass? See **[JamLoom](https://hannes-software.com/jamloom/)**. Want guitar amp/cab simulation with a practice looper? See **[Practice Rack](https://hannes-software.com/practice-rack/)**. Want to reverse-identify a mystery chord right now in your browser? Open our free **[Guitar Chord Generator & Namer](https://hannes-software.com/tools/guitar-chord-generator/)**.

---

## Visual Voicing Flow & Fretboard Grids

Every chord card reads left to right from the **thickest string (6)** to the **thinnest string (1)** (`0` = open string, `x` = muted string). Below is how **DADGAD** lets strings 3 and 4 ring open inside `Gmaj7`, compared with lifting one finger to form open `Cmaj7` in **E Standard**:

```text
DADGAD: Gmaj7 (5 2 0 0 2 4)
  D  A  D  G  A  D
        o  o
1 ├──┼──┼──┼──┼──┤
2 ├──●──┼──┼──●──┤ B, B
3 ├──┼──┼──┼──┼──┤
4 ├──┼──┼──┼──┼──● F#
5 ●──┼──┼──┼──┼──┤ G
  G  B  D  G  B  F#

E Std: Cmaj7 (x 3 2 0 0 0)
  E  A  D  G  B  E
  x        o  o  o
1 ├──┼──┼──┼──┼──┤
2 ├──┼──●──┼──┼──┤ E
3 ├──●──┼──┼──┼──┤ C
  -  C  E  G  B  E

Voicing Solver Pipeline
  Symbol ("Cmaj7/E")
          │
          ▼
  Tuning + Capo Recalc
          │
          ▼
  Reach / No-Barre / Open
          │
          ▼
  Arpeggio / Strum / Export
```

---

## Open D Tuning vs. DADGAD & Playable DADGAD Chord Cookbook

Players exploring alternate tunings frequently ask how **Open D tuning** differs from **DADGAD chords**. Only the **third string** changes — yet that single semitone completely changes how major, minor, and suspended chords sit under your left hand:

| Tuning | Open Strings (Low → High) | Strum All 6 Open | Why Guitarists Choose It | Browser Reference |
| --- | --- | --- | --- | --- |
| **Open D** | `D A D F♯ A D` | **D major** (3rd string = major 3rd `F♯`) | Instant resonant D-major triad; ideal for slide guitar, one-finger barres, and bright acoustic blues | [Open D Tuning Guide](https://hannes-software.com/tools/guitar-tunings/open-d/) |
| **DADGAD** | `D A D G A D` | **Dsus4** (3rd string = suspended 4th `G`) | Neither major nor minor until you fret `F♯` or `F`; lets ringing drones weave effortlessly through Celtic, folk, fingerstyle, and indie progressions | [DADGAD Tuning Guide](https://hannes-software.com/tools/guitar-tunings/dadgad/) |

To tune from **E Standard** (`E A D G B E`) into **DADGAD** (`D A D G A D`), lower the **6th**, **2nd**, and **1st** strings by one whole step and leave strings 5, 4, and 3 untouched.

### 12 Verified Playable DADGAD Guitar Chords (Key of D)

Read fret numbers from **low D (string 6)** to **high D (string 1)**. `0` = let the string ring open; `x` = skip or mute. Every pitch below is verified directly against `D–A–D–G–A–D`:

| Chord | Function in D | Frets (Low → High) | Sounding Notes | Voicing Tip |
| --- | --- | --- | --- | --- |
| **Dsus4** | `Isus4` | `0 0 0 0 0 0` | `D A D G A D` | All six strings open — resolves cleanly when you fret `F♯` |
| **D major** | `I` | `0 0 4 2 0 0` | `D A F♯ A A D` | Strings 3 and 2 play unison `A`; listen for them locking in tune |
| **D5** | `I5` | `0 0 0 2 0 0` | `D A D A A D` | One-finger open power drone — neutral between major and minor |
| **Dm** | `i` | `0 0 3 2 0 0` | `D A F A A D` | Drop just the 4th string from fret `4` to `3` to flip major → minor |
| **Em7** | `ii7` | `2 2 0 0 2 0` | `E B D G B D` | Open `D`, `G`, and high `D` ring across a warm minor seventh |
| **G major** | `IV` | `5 2 0 0 2 0` | `G B D G B D` | Wide open midrange; check bass note `G` on the 6th string |
| **Gmaj7** | `IVmaj7` | `5 2 0 0 2 4` | `G B D G B F♯` | Fret string 1 at fret `4` to lift the top note from `D` to `F♯` |
| **Gsus2** | `IVsus2` | `5 5 0 0 0 0` | `G D D G A D` | Easy two-finger alternative when `5 2 0 0 2 0` feels like a stretch |
| **A major** | `V` | `x 0 2 2 4 2` | `A E A C♯ E` | Clean dominant `V` with open 5th string `A` in the bass |
| **A7** | `V7` | `x 0 2 0 4 2` | `A E G C♯ E` | Lift the 3rd string off fret `2` so open `G` rings as the flat seventh |
| **A7sus4** | `V7sus4` | `x 0 2 0 0 0` | `A E G A D` | One-finger turnaround that pulls gently back into `D major` |
| **Bm7** | `vi7` | `x 2 4 2 0 0` | `B F♯ A A D` | Relative minor keeping the unison `A` and high open `D` ringing |

![Fretboard Lab displaying DADGAD Gmaj7 chord shapes (5 2 0 0 2 4) with third and fourth strings ringing open.](https://images.hannes-software.com/assets/fretboard-lab/screenshots/alternate-tuning-voicings-a44f911073.webp)

<sub><strong>DADGAD mode</strong> inspecting <strong>Gmaj7</strong> (<code>5 2 0 0 2 4</code>) — strings 3 and 4 stay open while fretting fret 4 on string 1 shifts the top note from <code>D</code> to <code>F♯</code>.</sub>

[Read the full DADGAD D–G–A chord shapes walkthrough →](https://hannes-software.com/fretboard-lab/help/find-chord-shapes-in-dadgad/)

### Alternate Tunings Quick-Reference Library

Switch tunings in Fretboard Lab and every voicing card, bass-note badge, and capo calculation updates automatically:

| Tuning | Open Strings (Low → High) | Common Styles | Online Chart |
| --- | --- | --- | --- |
| **E Standard** | `E A D G B E` | Rock, pop, jazz, classical | [E Standard](https://hannes-software.com/tools/guitar-tunings/e-standard/) |
| **Drop D** | `D A D G B E` | Low-`D` riffs, folk, classical D major | [Drop D](https://hannes-software.com/tools/guitar-tunings/drop-d/) |
| **DADGAD** | `D A D G A D` | Celtic, acoustic fingerstyle, modal drones | [DADGAD](https://hannes-software.com/tools/guitar-tunings/dadgad/) |
| **Open D** | `D A D F♯ A D` | Resonant D-major slide & open songwriting | [Open D](https://hannes-software.com/tools/guitar-tunings/open-d/) |
| **Open G** | `D G D G B D` | Blues, acoustic roots, open-string riffs | [Open G](https://hannes-software.com/tools/guitar-tunings/open-g/) |
| **Open C** | `C G C G C E` | Wide piano-like acoustic overtones | [Open C](https://hannes-software.com/tools/guitar-tunings/open-c/) |
| **Open E** | `E B E G♯ B E` | Bright electric slide & gospel voicings | [Open E](https://hannes-software.com/tools/guitar-tunings/open-e/) |
| **D Standard** | `D G C F A D` | Lower vocal keys & warmer string tension | [D Standard](https://hannes-software.com/tools/guitar-tunings/d-standard/) |

---

## Voice-Leading & Roman Numeral Progression Playbook

Knowing chords in isolation does not make an arrangement flow. Fretboard Lab’s **Progression Mode**, **Harmony explorer**, and **Compare fingerings** tools let you audition how one top melody note or bass line moves across an entire four- or five-bar sequence.

### Exercise 1 — Four-Bar `I – vi – IV – V` Top-String Melody (`C – Am – F – G`)

Set **Tuning** to **E Standard**, **Capo** to `0`, key **C Major**, and turn **Sevenths** off. Add four bars (four beats each) and switch playback to **Arpeggio** to hear the first string trace **`E → E → F → G`**:

| Bar | Roman Numeral | Chord | Frets (Low → High) | Top Note (String 1) | What to Listen For |
| --- | :---: | --- | --- | :---: | --- |
| 1 | **I** | **C** | `x 3 2 0 1 0` | `E` | Open high `E` establishes the top voice |
| 2 | **vi** | **Am** | `x 0 2 2 1 0` | `E` | Move only one finger (`C` bass → `A` bass) while `E` holds steady |
| 3 | **IV** | **F** | `x x 3 2 1 1` | `F` | Compact four-string grip lifts the top note by a half step (`E → F`) |
| 4 | **V** | **G** | `3 2 0 0 0 3` | `G` | Top note climbs cleanly to `G`, pulling back into bar 1 |

Want to hear this groove with bass and drums right now? Open [C–Am–F–G at 112 BPM in the free Chord Progression Generator](https://hannes-software.com/tools/chord-progression-generator/), mute the chord part, and play the four shapes above over the rhythm section.

[Read the full C–Am–F–G Progression Mode guide →](https://hannes-software.com/fretboard-lab/help/progression-mode/)

### Exercise 2 — Five-Bar "Balcony" Common-Tone Voicing Path (`96 BPM`)

Hold **`E` on fret 5 of the B string** continuously across all five bars while the bass walks `C → A → D → G → C` underneath. Keep string 1 muted (`x`) so the B string carries the top voice throughout:

| Bar | Chord | Frets (Low → High) | Role of Stationary `E` (B String, Fret 5) |
| --- | --- | --- | --- |
| 1 | **Cmaj7** | `x 3 5 4 5 x` | Major **3rd** — warm, stable opening color |
| 2 | **Am7** | `5 x 5 5 5 x` | Perfect **5th** — bass drops to `A` with almost zero hand movement |
| 3 | **Dm9** | `x 5 3 5 5 x` | Major **9th** — lush jazz tension sitting right on the same fret |
| 4 | **G13** | `3 x 3 4 5 x` | Major **13th** — bright dominant pull as the inner voice moves `F → B` |
| 5 | **Cmaj7** | `x 3 5 4 5 x` | Major **3rd** — smooth cadence back home |

Open **Compare fingerings**, alternate **Hear current fingerings** against **Hear suggested fingerings**, and check whether the suggested shapes preserve that top `E` melody before deciding whether to apply them.

![Fretboard Lab Roman numeral progression view showing Harmony in context with a Cmaj13 option and suggested voicing after step three.](https://images.hannes-software.com/assets/fretboard-lab/screenshots/roman-progression-navigation-09036b6772.webp)

<sub><strong>Harmony in context</strong> — reviewing diatonic substitutions (including <code>Cmaj13</code>), checking voice movement across adjacent bars, and choosing <strong>Replace selected</strong> or <strong>Continue progression</strong>.</sub>

[Read the full Balcony voice-leading walkthrough →](https://hannes-software.com/fretboard-lab/help/compare-guitar-voicing-paths/) · [Read the C / Cmaj7 quickstart →](https://hannes-software.com/fretboard-lab/help/quickstart/)

### Playability Filters & Vocabulary Practice Routine

| Control | What It Does | Everyday Use |
| --- | --- | --- |
| **Whole neck / Fret window** | Locks results to a neck zone (e.g., frets `5–8`) | Break out of open grips into mid-neck inversions |
| **Fret reach** | Caps max stretch between fretted fingers | Eliminate unplayable 5-fret stretches instantly |
| **Barres OFF** | Hides multi-string barre shapes | Surface comfortable 4-string & open voicings |
| **Prefer open strings** | Ranks open-string shapes first | Essential in **DADGAD**, **Open D**, and folk arrangements |
| **Capo fret** | Recalculates diagrams for the active capo | Keep charts accurate across vocal keys |
| **Harmony explorer** | Suggests diatonic & extended substitutions (`Cmaj13`, `Dm9`, `G13`) | Replace bar 3 or extend a progression in context |
| **Keyboard string audition (`v0.2.4`)** | Pluck single strings via keyboard + wider low-fret targets | Check unisons (e.g., strings 3 & 2 in DADGAD `D`) |

> [!TIP]
> **15-Minute Chord Vocabulary Practice Routine:** Lock Fretboard Lab to a 4-fret window (frets `5–8`) with **Barres** off, build `I – vi – IV – V` or `ii7 – V7 – Imaj7`, and audition in **Arpeggio** mode to trace the top-note melody. Master those four shapes, then shift the window to frets `9–12` and repeat.

---

## Community Edition vs. Optional Licensed Scope

**Fretboard Lab Community Edition** is free to download and use with no account and no time limit. You can look up chords, filter playable fingerings, switch into DADGAD or Open D with a capo, and audition full progressions for free. Optional licensing in **Professional** and **Team** adds `.fretboard` project saving and clean file exports for teaching, band rehearsals, and DAW handoff:

| Capability | Community Edition (Free) | Professional / Team (Optional) |
| --- | :---: | :---: |
| Chord lookup by symbol (`Am7`, `Cmaj7/E`, `Dm9`, `G13`) | ✅ Included | ✅ Included |
| Playability filters (fret reach, fret window, **Barres** off, **Prefer open strings**) | ✅ Included | ✅ Included |
| Standard, **DADGAD**, **Open D**, Drop D & alternate tunings + **Capo** | ✅ Included | ✅ Included |
| Roman numeral **Progression Mode**, **Harmony explorer** & **Compare fingerings** | ✅ Included | ✅ Included |
| **Arpeggio**, **Strum**, and individual-string audition playback | ✅ Included | ✅ Included |
| Save & reopen editable `.fretboard` project files | ❌ — | ✅ Included |
| Export scalable **SVG** chord diagrams (single shape or progression) | ❌ — | ✅ Included |
| Export printable **HTML** practice sheets (open in any browser → Print) | ❌ — | ✅ Included |
| Export **WAV** audio (**Strum**, **Arpeggio**, or **Together**) & **MIDI** (`.mid`) | ❌ — | ✅ Included |

[Read the SVG, HTML, WAV & MIDI export guide →](https://hannes-software.com/fretboard-lab/help/export-diagrams/) · [Compare desktop editions & licensing →](https://hannes-software.com/fretboard-lab/license/)

---

<div id="downloads"></div>

## Download Fretboard Lab 0.2.7

Fretboard Lab Community Edition is free to download and use.

- **Linux x64 (AppImage)** [fretboard-lab-0.2.7-linux-x64.AppImage](https://github.com/hannes-wan/fretboard-lab-official/releases/download/v0.2.7/fretboard-lab-0.2.7-linux-x64.AppImage) · 29.2 MiB
- **macOS universal** [fretboard-lab-0.2.7-macos-universal.dmg](https://github.com/hannes-wan/fretboard-lab-official/releases/download/v0.2.7/fretboard-lab-0.2.7-macos-universal.dmg) · 39.6 MiB
- **Windows x64** [fretboard-lab-0.2.7-windows-x64-setup.exe](https://github.com/hannes-wan/fretboard-lab-official/releases/download/v0.2.7/fretboard-lab-0.2.7-windows-x64-setup.exe) · 24.8 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/fretboard-lab/download/)

<details>
<summary><strong>Platform Installation Notes & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release publishes a [`SHA256SUMS`](SHA256SUMS) manifest so you can verify your installer before launching it:

- **Windows (`x64` `.exe`):** Direct NSIS installer for `Windows 10` / `Windows 11` (also listed on the Microsoft Store). Verify via PowerShell: `Get-FileHash .\fretboard-lab-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Open the DMG, drag **Fretboard Lab** to **Applications**, and verify via Terminal: `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distributions (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and launch via Terminal: `sha256sum -c SHA256SUMS --ignore-missing && chmod +x fretboard-lab-*.AppImage && ./fretboard-lab-*.AppImage` (on minimal systems without FUSE 2, append `--appimage-extract-and-run`).

</details>

---

## Troubleshooting & Architecture

<details>
<summary><strong>Troubleshooting Matrix — Unplayable Shapes, Alternate Tunings, Audio & Linux AppImage (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **No voicings appear after turning Barres off** | Fret window & open-string setting | Widen the allowed **fret reach** by 1 fret, switch from a narrow zone back to **Whole neck**, or enable **Prefer open strings**. |
| **Chord sounds right on paper but clashes in the bass** | Lowest sounding string on the chord card | Check slash-chord bass notes (e.g., `Cmaj7/E` puts `E` in the bass; in DADGAD check whether `G` has `G` or open `D` as the lowest note). |
| **Capo shapes do not match my guitar in DADGAD** | Tuning + Capo order | Set **Tuning** to **DADGAD** and select the exact **Capo** fret before picking a shape; every diagram recalculates automatically. |
| **Progression playback makes no sound** | System audio device & app volume | Confirm your headphones or interface are selected as the active OS output, test plucking a single string from the keyboard, and switch between **Arpeggio** and **Strum**. |
| **Printed chord sheet looks blurry when resized** | Export format choice | Export **SVG diagrams** (`.svg`) for vector artwork in docs/slides, or choose **Practice sheet** (`.html`) and print straight from your browser. |
| **Linux AppImage does not open on double-click** | Execute permission or `libfuse2` | Run `chmod +x fretboard-lab-*-linux-x64.AppImage && ./fretboard-lab-*-linux-x64.AppImage`, or pass `--appimage-extract-and-run`. |

</details>

<details>
<summary><strong>Under the Hood — Native Rust Engine, Local Audio & Privacy (Click to Expand)</strong></summary>

<br>

- **Native Rust + `egui` desktop UI:** Replaces legacy web-shell overhead with direct native rendering, crisp HiDPI scaling, and instant keyboard/pointer responsiveness — no Electron or Chromium runtime bundled.
- **Deterministic voicing engine:** Generates and filters chord fingerings locally on CPU for any supported tuning and capo position, respecting string-muting rules, reach bounds, barre constraints, and bass-note inversions.
- **100% offline & privacy-first:** No account sign-in, no cloud upload of your chord progressions or `.fretboard` projects, and no internet connection required after download.
- **Mobile companion available:** Fretboard Lab also offers a companion mobile edition documented at [hannes-software.com/fretboard-lab/mobile/](https://hannes-software.com/fretboard-lab/mobile/).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. What is free in Fretboard Lab Community Edition?</strong></summary>

<br>

**Fretboard Lab Community Edition is free to download and use** on Windows, macOS, and Linux with no account or trial expiration. It includes chord symbol lookup (`Am7`, `Cmaj7/E`, extensions), playable voicing generation with fret-reach, open-string, and no-barre filters, **E Standard**, **DADGAD**, **Open D**, and other alternate tunings with capo support, plus Roman numeral **Progression Mode**, **Harmony explorer**, **Compare fingerings**, and **Arpeggio** / **Strum** audition playback. Saving `.fretboard` projects and exporting **SVG**, printable **HTML**, **WAV**, and **MIDI** are optional licensed workflows in Professional and Team.

</details>

<details open>
<summary><strong>2. What are the easiest guitar chords in DADGAD, and how does Open D tuning compare to DADGAD?</strong></summary>

<br>

Only the third string differs: **Open D** (`D A D F♯ A D`) strums an open **D major** triad, whereas **DADGAD** (`D A D G A D`) strums an open **Dsus4** that stays harmonically open until you fret `F♯` (major) or `F` (minor). Start with four core DADGAD chords (`0` = open, `x` = muted): **D major** (`0 0 4 2 0 0`), **G major** (`5 2 0 0 2 0`), **Gmaj7** (`5 2 0 0 2 4`), and **A major** (`x 0 2 2 4 2`), plus one-finger **D5** (`0 0 0 2 0 0`) and **A7sus4** (`x 0 2 0 0 0`). See our [DADGAD chord shapes guide](https://hannes-software.com/fretboard-lab/help/find-chord-shapes-in-dadgad/) and free browser [DADGAD tuning chart](https://hannes-software.com/tools/guitar-tunings/dadgad/).

</details>

<details open>
<summary><strong>3. Can I find guitar chord shapes without barres or wide hand stretches?</strong></summary>

<br>

Yes. Turn **Barres** off in the voicing filters and reduce **fret reach** to the widest span your fretting hand comfortably plays. If a complex jazz extension has no matching shape in a tight zone, widen the fret region to **Whole neck** or enable **Prefer open strings** to surface lighter 4-string and open-voiced grips.

</details>

<details>
<summary><strong>4. Can you suggest a practice routine using chord lookup tools to improve my chord vocabulary?</strong></summary>

<br>

Yes. Choose a familiar four-bar progression (`I – vi – IV – V` in C major or `Cmaj7 – Am7 – Dm9 – G13` from the Balcony exercise), restrict Fretboard Lab to one 4-fret window (such as frets `5–8`), and disable barres. Audition the sequence in **Arpeggio** mode so you hear the top string melody connect cleanly, practice those four grips until transitions are smooth, then open **Compare fingerings** to test a second voicing set higher up the neck. Repeating one progression across three neck positions builds far more transferable vocabulary than memorizing static chord sheets.

</details>

<details>
<summary><strong>5. Does Fretboard Lab work with DADGAD guitar tabs or replace a tab player?</strong></summary>

<br>

Fretboard Lab focuses on **playable chord shapes, fret numbers, voice leading, and printable chord diagrams** in DADGAD and other tunings rather than scrolling multi-track tablature scores. You get exact fret strings like `0 0 4 2 0 0` and `5 2 0 0 2 4` plus **Arpeggio** and **Strum** audio — and with Professional or Team you can export **MIDI** (`.mid`) into any DAW or notation editor or print a clean **HTML** practice sheet for rehearsal.

</details>

<details>
<summary><strong>6. Does Fretboard Lab use cloud AI to generate guitar chords?</strong></summary>

<br>

No — and that is intentional. Rather than sending prompts to a cloud AI model that can hallucinate impossible seven-fret fingerings, Fretboard Lab runs a deterministic local **voicing solver** on your computer that verifies exact note pitches, string tuning, capo offset, bass-note inversions, fret span, and barre rules offline in real time.

</details>

<details>
<summary><strong>7. What chord symbols can I type into the chord field?</strong></summary>

<br>

Enter one chord at a time — triads (`C`, `Dm`), sevenths (`Am7`, `Cmaj7`, `G7`), extended harmonies (`Dm9`, `G13`, `Cmaj13`), suspended shapes (`Dsus4`, `A7sus4`), and slash-chord inversions (`Cmaj7/E`). Pick a voicing card, click **Add to progression**, and move to the next bar.

</details>

<details>
<summary><strong>8. Can I use DADGAD or Open D with a capo?</strong></summary>

<br>

Yes. Select **DADGAD** (or **Open D**, **Drop D**, **Open G**, etc.) and set the **Capo** fret before choosing shapes. Every voicing diagram and sounding-note calculation updates automatically to reflect the active tuning and capo position.

</details>

<details>
<summary><strong>9. How do I figure out "what chord is this" when I invent a shape on my guitar?</strong></summary>

<br>

For instant reverse chord naming in your browser with zero installation, click the frets you are holding in our free **[Guitar Chord Generator & Namer](https://hannes-software.com/tools/guitar-chord-generator/)**, search shapes in **[Guitar Chord Finder](https://hannes-software.com/tools/guitar-chord-finder/)**, or map notes across the whole neck in **[Online Guitar Fretboard](https://hannes-software.com/tools/online-guitar-fretboard/)**.

</details>

<details>
<summary><strong>10. How do I print a guitar chord chart for students or a band rehearsal?</strong></summary>

<br>

In **Professional** or **Team**, open **Export…**, select **Practice sheet** (`.html`), choose **Whole progression**, add a title, and open the saved HTML file in any browser to print clean, crisp diagrams in order. Need a single vector graphic for a lesson handout or blog post? Choose **SVG diagrams** (`.svg`). For audio demos or DAW editing, export **WAV** (**Strum**, **Arpeggio**, or **Together**) or **MIDI** (`.mid`). See the [export walkthrough](https://hannes-software.com/fretboard-lab/help/export-diagrams/).

</details>

<details>
<summary><strong>11. What changed in Fretboard Lab 0.2.4?</strong></summary>

<br>

Version `0.2.4` runs on the native Rust + `egui` desktop workbench across Windows, macOS (Universal Apple Silicon & Intel), and Linux (AppImage), widens low-fret click targets for accurate note picking, and adds direct computer-keyboard single-string audition so you can check individual notes without triggering full progression playback.

</details>

<details>
<summary><strong>12. Are there free browser guitar tools I can use alongside Fretboard Lab?</strong></summary>

<br>

Yes — Hannes Software provides ad-free, zero-login web utilities right next to Fretboard Lab: **[Guitar Chord Generator & Namer](https://hannes-software.com/tools/guitar-chord-generator/)**, **[Guitar Chord Finder](https://hannes-software.com/tools/guitar-chord-finder/)**, **[Online Guitar Fretboard](https://hannes-software.com/tools/online-guitar-fretboard/)**, **[Guitar Tunings](https://hannes-software.com/tools/guitar-tunings/)**, **[Guitar Scale Finder](https://hannes-software.com/tools/guitar-scale-finder/)**, **[Guitar Tuner](https://hannes-software.com/tools/guitar-tuner/)**, and **[Transpose Chords](https://hannes-software.com/tools/transpose-chords/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero account or subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Practice Rack** | Offline guitar amp & cab IR simulator, effects pedalboard, looper & VST3/AU plugin | [hannes-software.com/practice-rack/](https://hannes-software.com/practice-rack/) |
| **JamLoom** | Offline chord-chart backing track creator with bass, drums, loops & part muting | [hannes-software.com/jamloom/](https://hannes-software.com/jamloom/) |
| **Guitar Weave** | Chord-driven acoustic & electric guitar accompaniment generator & DAW plugin | [hannes-software.com/guitar-weave/](https://hannes-software.com/guitar-weave/) |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch slowdowner & A-B practice looper | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Type Piano** *(100% Free)* | Offline 88-key virtual piano for computer & USB MIDI keyboards with live chord OLED | [hannes-software.com/type-piano/](https://hannes-software.com/type-piano/) |
| **Free Browser Guitar Tools** | [Chord Generator](https://hannes-software.com/tools/guitar-chord-generator/) · [Chord Finder](https://hannes-software.com/tools/guitar-chord-finder/) · [Guitar Fretboard](https://hannes-software.com/tools/online-guitar-fretboard/) · [DADGAD](https://hannes-software.com/tools/guitar-tunings/dadgad/) · [Open D](https://hannes-software.com/tools/guitar-tunings/open-d/) · [Scale Finder](https://hannes-software.com/tools/guitar-scale-finder/) · [Guitar Tuner](https://hannes-software.com/tools/guitar-tuner/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Fretboard Lab help](https://hannes-software.com/fretboard-lab/help/) · [Report a bug](https://github.com/hannes-wan/fretboard-lab-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Fretboard Lab installers here. The [software license](LICENSE.md) covers use and redistribution.
