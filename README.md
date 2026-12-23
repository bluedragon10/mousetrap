# Mousetrap

A single-file web app with a big scare button that plays high-frequency ultrasonic sweeps, erratic pulses, and modulated warbles via the Web Audio API.

## Features

- **Big Scare Button** with animated sonar rings and live waveform/spectrum visualizer
- **4 Sound Modes:**
  - **Rodent Sweep** (`17.0 – 21.5 kHz`) — continuous oscillating high-frequency sweep
  - **Erratic Pulse** (`15.0 – 22.0 kHz`) — randomized sawtooth bursts
  - **Dual Warble** (`14.0 – 21.0 kHz`) — frequency-modulated dual-oscillator screech
  - **Speaker Test** (`4.0 – 8.0 kHz`) — audible tone sweep to confirm speaker output
- **Custom Controls:** volume, min/max frequency sliders (clamped safely below Nyquist), sweep speed, and optional hold-to-scare mode
- **Keyboard Shortcuts:** `Space` / `Enter` to toggle, `Esc` to stop
- **Offline & Zero Dependencies:** just open `index.html` in any modern browser

## Usage

Open `index.html` in a browser (or visit the GitHub Pages site if enabled), pick a mode, and press **SCARE**.

## Safety & Limitations

- Most phone and laptop speakers lose volume sharply above ~18–20 kHz. Use **Speaker Test** to verify audio output first.
- Keep high frequencies away from human ears at close range and away from pets (dogs, cats, birds, hamsters, or pet rodents).
- Acoustic deterrents alone are rarely enough for a persistent infestation—combine with sealing entry gaps and physical traps.
