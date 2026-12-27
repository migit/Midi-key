# MPK Studio Pro

A zero-dependency, single-file browser DAW inspired by hardware grooveboxes and FL Studio’s Channel Rack. Built for both desktop PCs and smartphones, with plug-and-play **Web MIDI** support tailored for the **AKAI MPK mini** (and any class-compliant MIDI controller).

> **One file. No build step. No install.** Drop `index.html` onto any local or HTTPS web server and start making beats.


## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/946b96c5-4894-43e9-9110-30e32acd59af" alt="Channel Rack" width="100%" /><br />
      <sub><b>Channel Rack</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/7785ec3e-127b-4c51-a64a-3c1a448b38c9" alt="Pads & Presets" width="100%" /><br />
      <sub><b>Pads &amp; Presets</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/7fc15bde-fc25-45fa-8197-3fb9588c1cd9" alt="Keys & Synth Macros" width="100%" /><br />
      <sub><b>Keys &amp; Synth Macros</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/243b9d91-d0b4-4572-8950-a0b462b8f0a5" alt="Mix & MIDI CC Map" width="100%" /><br />
      <sub><b>Mix &amp; MIDI CC Map</b></sub>
    </td>
  </tr>
</table>





---

##  Features

###  FL Studio–Style Channel Rack
- **16-step grid per bar** with 4-step beat grouping, glowing LED step buttons, and live playhead tracking (`2` or `4` bar loops)
- **Mobile-first horizontal panning** with a dedicated **Overview Grab Bar**, hit-density pips, sticky left channel controls, and a **🖐 Scroll / Edit** toggle to prevent accidental taps on touchscreens
- **Per-channel controls**: Mute/Solo LED dot, mini Volume & Pan rotary knobs, audition button, and quick-fill menu
- **Inline Velocity Graph Editor** to shape ghost notes, builds, and accents by dragging bars
- **Pattern tools**: `Dup` (duplicate bar), `Dice` (musical variation), and `Follow` (auto-scroll with playhead)

###  Pads & Multi-Genre Presets
- **Responsive pad grid** (4×4 on mobile, 8×2 on desktop) with desktop keyboard shortcuts (`1–4`, `Q–R`, `A–F`, `Z–V`)
- **Multi-genre starter presets** grouped by style:
  - *Hip-Hop & Bass*: Boom bap, Trap, UK drill, Lo-fi, Phonk
  - *Electronic & Dance*: House, Techno, Synthwave, DnB
  - *Pop, Rock & Funk*: Pop, Funk, Rock
  - *World & Groove*: Reggaeton, Afrobeats, Amapiano
- **Note Repeat / Roll** (`1/8`, `1/16`, `1/32`), **Quantize** (`1/4`, `1/8`, `1/16`), and **drag-and-drop custom audio sample loading** onto any pad

###  Keys & Sound Engine
- **2-octave playable on-screen keyboard** with live MIDI key animation and pitch-bend readout
- **Built-in Web Audio synths**: 808 bass, Saw lead, Sine whistle, String pad, Chiptune, Pluck, FM Bell, and Sub Bass
- **FluidR3 GM sampled instruments** across Keys, Bass, Strings & Guitar, Brass & Wind, and Mallets & Lead (loaded on demand and cached in the browser)
- **Rotary macro knobs** for filter, envelope, and FX shaping

###  Mix & Export
- **Vertical Master fader** with live **stereo LED dB meter** and real-time oscilloscope
- **Fixed 6-icon transport bar**: Play/Stop, Record, Undo, Clear, Metronome, and **Bounce Audio** (records live output to a downloadable audio file with a live timer)
- **Project backup**: Export and import your session as **JSON**

###  Hardware Web MIDI (AKAI MPK mini Ready)
- **Automatic hot-plug detection** with input port selector (`All inputs` or specific device), LED activity indicator, and live MIDI monitor readout
- **MIDI Learn** for pads plus customizable **CC Learn** mapping for hardware knobs (with one-click reset)
- **Default CC Map**:
  | Target | Default CC# |
  | :--- | :---: |
  | Master Vol | `7` |
  | Cutoff | `74` |
  | Resonance | `71` |
  | Reverb | `91` |
  | Attack | `73` |
  | Pitch (st) | `76` |
  | Swing | `77` |
  | Tempo BPM | `78` |

---

## Quick Start

1. Download or clone the repository containing `index.html`.
2. Serve it over **localhost** or **HTTPS** (required by browsers for Web MIDI and reliable audio recording):
   ```bash
   python3 -m http.server 8000

   Open http://localhost:8000 in Chrome, Edge, or Opera (Web MIDI is not supported by default in Safari/Firefox).

Click Connect to unlock Web Audio and bind your MIDI controller.

Mobile Tips
Leave 🖐 Scroll enabled when panning across steps 1–16, or drag the Overview Grab Bar directly above the Channel Rack to jump between beats without dropping notes.

Toggle Follow on to keep the active beat centered during playback.

Credits
Sampled instruments: FluidR3 GM (CC BY 3.0), packaged by gleitz.

License
This project uses the MIT License.

In simple terms: you are free to use, copy, change, share, and even sell projects based on this code for hobby or commercial work as long as you keep the original copyright notice and license text when sharing copies. Add a LICENSE file with the full MIT text in the repository root
