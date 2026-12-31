# NDS (Noise-Driven Synthesis) Architecture v4.6.1
**A Waveform-Free Acoustic Resynthesis Engine Driven by White Noise and 5-Point Key Scaling**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25818514.svg)](https://doi.org/10.5281/zenodo.25818514)

- **Author:** sydneyminato
- **Date:** December 31, 2026
- **Method:** NDS (Noise-Driven Synthesis / ノイズ駆動合成方式)
- **License:** MIT License (Code) / CC BY 4.0 (Documentation & Audio Demo)

---
## Screenshots (動作画面)

### 9ゾーン別スロット & 5点キーボードスケーリング
（ここに1枚目をドラッグ＆ドロップ）

<img width="1365" height="945" alt="スクリーンショット 2026-12-31 11 19 12" src="https://github.com/user-attachments/assets/97520907-bb13-426d-b886-403eca8d4670" />
### 5点スケーリンググラフ・グローバルパラメータ & テスト鍵盤
（ここに2枚目をドラッグ＆ドロップ）

<img width="1365" height="449" alt="スクリーンショット 2026-12-31 11 25 48" src="https://github.com/user-attachments/assets/6c44b010-9f9d-4691-8ed1-26f5cbf540cd" />


## 1. Overview (概要)

**NDS (Noise-Driven Synthesis)** is a waveform-free synthesis architecture that reconstructs expressive, playable acoustic instruments using **only white noise** and **a compact blueprint of bandpass filter parameters (~2–3 KB binary equivalent)**.

Unlike traditional PCM samplers or SoundFonts that store megabytes to gigabytes of audio waveforms, NDS stores **zero bytes of raw audio waveforms**. Instead, it represents acoustic instruments using:
1. **Harmonic Band Blueprints** (center frequency, Q-factor, relative gain, decay time) extracted across 9 half-octave zones (`C1` to `C5`, matching classic digital workstation key-zone densities such as the Korg M1).
2. **5-Point Continuous Key Scaling** (`C1 / C2 / C3 / C4 / C5`) interpolating Q-factor, band count, decay duration, attack frequency/amount, and body resonance across the keyboard.
3. **Decoupled Attack & Body Resonance Layers** generated dynamically from white noise bursts and low-frequency bandpass filtering (60–110 Hz).

**NDS（Noise-Driven Synthesis / ノイズ駆動合成方式）** は、生のPCM波形データを一切保持せず、**ホワイトノイズ**と**わずか数KBのバンドパス設計図（中心周波数・Q値・ゲイン・減衰時間）** のみから、演奏可能なアコースティック音色を再合成する新方式の音源アーキテクチャです。

---

## 2. Included Files (同梱ファイル)

- `index.html` (`noise_driven_synth_lab_v4_6_1_import_json.html`)  
  Self-contained browser implementation (Web Audio API & Web MIDI API). Supports audio extraction, 9-zone multi-mapping, real-time 5-point key scaling visualization, and JSON Export/Import.
- `noise_driven_v4_6_5pt_keyscaling.json`  
  Exported NDS-Piano preset containing 9 zones of bandpass parameters and 5-point key scaling curves.
- `Elise.mp3`  
  Audio demonstration performed using the NDS engine with zero external PCM piano samples.

---

## 3. Core Technical Features (技術要件・先行技術仕様)

1. **9-Zone Half-Octave Partitioning (`C1` to `C5`)**
   Limits pitch-shifting artifacts to ±3 semitones while maintaining an ultra-small memory footprint (~16 bytes per band in binary representation: 4 × 32-bit floats).
2. **Low-Register Adaptive Profile**
   Automatically lowers Q-factor and increases band density in lower octaves (`C1`–`C2`) to prevent sluggish filter rise times and capture dense bass overtones.
3. **5-Point Piecewise Linear Key Scaling**
   Breakpoints at MIDI `24 (C1), 36 (C2), 48 (C3), 60 (C4), 72 (C5)` control:
   - Base Q-factor & Extracted Band Count
   - Note Decay Duration (preventing unnaturally long sustain in higher registers)
   - Hammer Attack Center Frequency & Mix Level
   - Cabinet Body Resonance Mix (60–110 Hz)

---

## 4. Data Footprint Comparison (データ容量の比較目安)

| Synthesis Method | Approximate Data Size (Piano) | Waveform Data |
| :--- | :--- | :--- |
| **Traditional Acoustic Piano Sampler** | Hundreds of MB – Tens of GB | Required |
| **Classic 1988 PCM Workstation (e.g., Korg M1)** | ~200–400 KB | Required (short looped PCM) |
| **NDS (Noise-Driven Synthesis) v4.6.1** | **~2.5–3.0 KB (binary equivalent)** | **0 bytes (White Noise only)** |

---

## 5. Future Roadmap (今後の展開)

- **NDS-Piano:** Acoustic piano resynthesis (released in v4.6.1)
- **NDS-GM / NDS-Drums:** Lightweight General MIDI bank (~150–350 KB estimated for 128 instruments + drum kit)
- **NDS for AL-ZERO OS:** Bare-metal real-time DSP implementation in Zig

---

## 6. Usage (使い方)

1. Open `index.html` in a Web MIDI-compatible browser (e.g., Google Chrome), or visit the GitHub Pages demo.
2. Click **"Import JSON（設定・バンド復元）"** and load `noise_driven_v4_6_5pt_keyscaling.json`.
3. Click **"Web MIDI 接続"** to play via a MIDI keyboard or DAW virtual MIDI bus (e.g., macOS IAC Driver), or use the on-screen keyboard.

**[▶ ブラウザで今すぐ試す（Live Demo）](https://sydneyminato.github.io/NDS/)**
