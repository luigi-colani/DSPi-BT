# DSPi Firmware

> **DSPi-BT 1.1.12: DSPi with Bluetooth output, Access point and web console.** This is a fork of the official
> [WeebLabs DSPi](https://github.com/WeebLabs/DSPi) v1.1.7. On a **Raspberry Pi Pico 2 W** it can send a pair of outputs
> to Bluetooth headphones or a speaker, also while a phone plays to it over Bluetooth, see
> [Bluetooth Audio Output](#bluetooth-audio-output-pico-2-w). It also serves a web console and can span its own Wi-Fi
> network. On other boards, use the official firmware.
>
> **Host app:** use the matching DSPi Console 1.1.12 from
> [luigi-colani/DSPi-Console-BT](https://github.com/luigi-colani/DSPi-Console-BT). The official DSPi Console does not
> know the headphone commands.
>
> **Status:** new. Receiving from a phone and sending to headphones at the same time has been tried with one phone and one
> pair of headphones on a Pico 2 W, for a few minutes. Long runs and other models have not been tested yet.

**DSPi** transforms a Raspberry Pi Pico or other RP2040/RP2350-based board into a very competent and inexpensive little digital audio processor. It acts as a USB sound card with an onboard DSP engine, allowing you to make use of essential tools like room correction, active crossovers, parametric EQ, time alignment, loudness compensation, headphone crossfeed, limiting and bass enhancement.

It is my hope that the RP2040 and RP2350 will garner a reputation as the "swiss army knife of audio for less than a cup of coffee".

Feel free to join the [official Discord server](https://discord.gg/RCyqxAQ5xS) for development updates, discussion or to request assistance!

---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [Platform Support](#platform-support)
- [Audio Signal Chain](#audio-signal-chain)
- [Hardware Setup](#hardware-setup)
- [Inputs](#inputs)
  - [Wireless Inputs](#wireless-inputs)
- [Outputs](#outputs)
  - [PWM Slots](#pwm-slots)
  - [Bluetooth Audio Output (Pico 2 W)](#bluetooth-audio-output-pico-2-w)
- [DSP Features](#dsp-features)
  - [Matrix Mixer](#matrix-mixer)
  - [Parametric Equalization](#parametric-equalization)
  - [Crossover Filters](#crossover-filters)
  - [Per-Input Preamp](#per-input-preamp)
  - [Volume Leveller](#volume-leveller)
  - [Stereo Upmixer (RP2350)](#stereo-upmixer-rp2350)
  - [Stereo Spatializer](#stereo-spatializer)
  - [Headphone Crossfeed](#headphone-crossfeed)
  - [Subharmonic Synthesizer](#subharmonic-synthesizer)
  - [Psychoacoustic Bass](#psychoacoustic-bass)
  - [Tube Preamp Emulation](#tube-preamp-emulation)
  - [Tone Controls](#tone-controls)
  - [Loudness Compensation](#loudness-compensation)
  - [Output Limiter](#output-limiter)
  - [Volume Controls](#volume-controls)
  - [Spectrum Analyser](#spectrum-analyser)
  - [Signal Generator](#signal-generator)
  - [Channel Links](#channel-links)
- [Control over Wi-Fi and Bluetooth](#control-over-wi-fi-and-bluetooth)
- [Control Surfaces](#control-surfaces)
  - [Automations](#automations)
- [User Presets](#user-presets)
- [Developer Reference](#developer-reference)
  - [System Architecture](#system-architecture)
  - [Performance Tuning](#performance-tuning)
  - [Control Interfaces](#control-interfaces)
  - [System Telemetry](#system-telemetry)
  - [Runtime Pin Configuration](#runtime-pin-configuration)
  - [USB Audio Loopback Capture (DSPI_LOOPBACK)](#usb-audio-loopback-capture-dspi_loopback)
- [Building from Source](#building-from-source)
- [Detailed Specifications](#detailed-specifications)
- [License](#license)

---

## Key Capabilities

*   **USB Audio Interface:** Plug-and-play under macOS, Windows, Linux, and iOS. Stereo 16-bit and 24-bit PCM at 44.1, 48, and 96 kHz. The RP2350 also offers 4, 6, and 8-channel modes at 48 kHz.
*   **Multiple Inputs:** Up to four selectable S/PDIF inputs, I2S input (DSPi as clock master, or slaved to an external master), and 8-channel ADAT lightpipe input on RP2350, which also decodes AC-3 and DTS from S/PDIF. LG Sound Sync volume and mute can optionally drive the DSPi volume.
*   **S/PDIF, I2S or PWM Outputs:** Up to four independent stereo output slots (8 channels on RP2350, 4 on RP2040). Each slot can be switched at runtime between 24-bit S/PDIF, 24-bit I2S and PWM, which needs only an analog filter in place of a DAC. I2S slots share a common BCK/LRCLK and can optionally produce a 128× or 256× master clock. All slots stay sample-aligned with each other.
*   **ADAT Output (RP2350):** An 8-channel lightpipe output that mirrors outputs 1-8.
*   **Bluetooth Audio Output (Pico 2 W):** Sends any one output pair to Bluetooth headphones or a speaker (A2DP, SBC at 44.1 or 48 kHz) while the wired outputs keep playing. A phone can play to the DSPi over Bluetooth at the same time.
*   **Wireless Inputs (Pico W and Pico 2 W):** Music from a phone over Bluetooth. The Pico 2 W adds AAC, aptX and aptX HD to Bluetooth's SBC, and receives AirPlay and VBAN over Wi-Fi.
*   **Control over Wi-Fi and Bluetooth:** DSPi Console works without a USB cable. A Pico 2 W also serves a web console to any browser and can span its own encrypted Wi-Fi network.
*   **Unified Channel Model:** Every input is a first-class channel with its own preamp, 10-band PEQ and meter. Every output has its own PEQ, crossovers, gain, mute, delay, and limiter.
*   **Matrix Mixer:** Route any input to any output with per-crosspoint gain and phase invert. 8x8 on RP2350, 2x4 on RP2040.
*   **Parametric Equalization:** 10 PEQ bands per channel with 13 filter types, including first-order shelves and the Linkwitz Transform. 160 bands in total on RP2350 and 60 on RP2040. Any band can be bypassed without losing its settings. The RP2350 uses a hybrid SVF/biquad design for better low-frequency accuracy.
*   **Active Crossovers:** 4 crossover filters per output: Linkwitz-Riley, Butterworth, and Bessel low/high-pass up to 8th order (48 dB/oct).
*   **Bass Enhancement:** A dbx-style subharmonic synthesizer and a psychoacoustic "missing fundamental" bass enhancer, each selectable per output.
*   **Tube Preamp Emulation:** 16 modelled tube types with rectifier sag and output transformer, per output.
*   **Output Limiter:** A brickwall lookahead peak limiter on every output, with link groups.
*   **Volume Leveller:** An RMS upward compressor that lifts quiet content toward a target level without amplifying loud passages.
*   **Loudness Compensation:** Volume-dependent EQ based on ISO 226:2003, selectable per output.
*   **Tone Controls:** Bass, treble and tilt, up to 12 dB either way, selectable per output. The loudest end stays at 0 dB and the rest is cut, so they need no headroom. Two more modes follow the Quad 33 and Quad 34 preamplifiers.
*   **Headphone Crossfeed:** BS2B-based crossfeed with interaural time delay, selectable per output pair.
*   **Stereo Spatializer:** Adjusts the stereo width, or cancels the crosstalk between two speakers, selectable per output pair.
*   **Stereo Upmixer (RP2350):** Derives centre and surround channels from a stereo source.
*   **Time Alignment:** Per-output delay of up to 42 ms on RP2350 and 21 ms on RP2040 (at 48 kHz).
*   **Selectable Output Latency:** From 0.67 ms to 8 ms, trading latency against tolerance of host timing jitter.
*   **Spectrum Analyser and Signal Generator:** A built-in third-octave RTA on any input or output, and a 15-type test signal generator for setup and measurement.
*   **Control Surfaces:** Wire your own buttons, encoders, pots, LEDs, IR remote, and character or OLED displays directly to spare GPIOs.
*   **Automations:** Lists of actions that run by themselves when something happens, for example loading a preset when DTS arrives.
*   **Channel Links:** Up to 12 links that let channels share EQ, crossovers, gain, mute and delay.
*   **External Control:** Besides the USB vendor interface, DSPi can be controlled over UART or I2C by a microcontroller, such as a front-panel board.
*   **Configurable Pins:** Every output, input, and clock pin can be reassigned at runtime to suit custom PCB layouts, with no reflashing required.
*   **10-Slot Preset System:** Save, load, and name up to 10 complete configurations. Preset switches fade to silence first, so they don't pop.
*   **Diagnostics:** Per-channel peak/clip metering, CPU load per core, USB error counters, output ring health, S/PDIF input rate, clock trim, and temperature.
*   **Firmware Update via USB:** A vendor command reboots the device into the UF2 bootloader, so the host app can push new firmware without a BOOTSEL press.

---

## Platform Support

| Feature | RP2040 (Pico) | RP2350 (Pico 2) |
|---------|---------------|-----------------|
| **System Clock** | 307.2 MHz (overclock) | 307.2 MHz |
| **Core Voltage** | 1.15 V | 1.15 V |
| **Sample Rates** | 44.1 / 48 / 96 kHz | 44.1 / 48 / 96 kHz |
| **Audio Processing** | Q28 fixed-point | Single-precision float |
| **Channels** | 6 (2 inputs + 4 outputs) | 16 (8 inputs + 8 outputs) |
| **USB Input** | Stereo | Stereo, plus 4/6/8 channels at 48 kHz |
| **S/PDIF Inputs** | 4 selectable | 4 selectable, with AC-3 and DTS decoding |
| **I2S Input** | Stereo, master or slave | Up to 8 channels, master or slave |
| **ADAT Input / Output** | No | 8 channels each |
| **Bluetooth Input** | Pico W: SBC | Pico 2 W: SBC, AAC, aptX, aptX HD |
| **AirPlay and VBAN Input** | No | Pico 2 W |
| **Bluetooth Output** | No | Pico 2 W, `DSPI_BT_SOURCE` build |
| **Control over Wi-Fi and Bluetooth** | Pico W | Pico 2 W |
| **Web Console, Own Wi-Fi Network** | No | Pico 2 W |
| **Output Slots** | 2 stereo (each S/PDIF, I2S or PWM) | 4 stereo (each S/PDIF, I2S or PWM) |
| **Output Bit Depth** | 24-bit (S/PDIF and I2S) | 24-bit (S/PDIF and I2S) |
| **Matrix Mixer** | 2x4 | 8x8 |
| **PEQ Bands** | 10 per channel (60 total) | 10 per channel (160 total) |
| **Crossover Bands** | 4 per output | 4 per output |
| **Max Delay** | 1023 samples (21 ms at 48 kHz) | 2047 samples (42 ms at 48 kHz) |
| **Stereo Upmixer** | No | Yes |
| **Math Engine** | Hand-optimized ARM assembly | Hardware FPU (hybrid SVF/biquad EQ) |
| **Dual-Core EQ** | Yes (Core 1 processes outputs 3-4) | Yes (Core 1 processes outputs 3-8) |
| **User Presets** | 10 slots | 10 slots |

Both platforms run at 307.2 MHz at 1.15 V. The clock is fixed, with no rate-dependent switching, and the audio clock dividers are integer at every supported sample rate. When DSPi follows an external clock (S/PDIF, ADAT, or I2S slave input), it trims the system PLL by a few ppm to track the source rather than resampling. The RP2350 has much more processing headroom thanks to its hardware floating-point unit, which is why it gets more channels, the upmixer, and the hybrid SVF/biquad filters.

---

## Audio Signal Chain

DSPi processes audio in a linear, low-latency pipeline. The order is the same on both platforms, except that the upmixer exists only on RP2350.

```
Input:  USB (stereo 16/24-bit at 44.1/48/96 kHz; RP2350 also 4/6/8 ch at 48 kHz)
        or S/PDIF 1-4, I2S (master or slave), ADAT (RP2350)
        or Bluetooth (Pico W, Pico 2 W), AirPlay, VBAN (Pico 2 W)
    |
PASS 1    Per-input preamp
    |
PASS 2    Input PEQ (10 bands per input) -> input meters / RTA input tap
    |
PASS 2.5  Volume Leveller (optional)
    |
PASS 4    Matrix Mixer (2x4 on RP2040, 8x8 on RP2350)
          Upmixer injection (RP2350 only, optional)
          Signal generator injection (when active)
    |
PASS 4.5  Stereo Spatializer -> Headphone Crossfeed (per output pair, optional)
    |
PASS 5    Per output:
            Subharmonic Synth -> Psychoacoustic Bass -> Tube Preamp
            -> Crossover -> Output PEQ -> Tone
            -> Output Gain x User Volume x Master Volume (and mute)
            -> Loudness Compensation -> Limiter -> Delay
            -> output meters / RTA output tap
    |
    +-- Out 1-2 --> S/PDIF, I2S or PWM slot 0 (data: GPIO 6 default)
    +-- Out 3-4 --> S/PDIF, I2S or PWM slot 1 (data: GPIO 7 default)
    +-- Out 5-6 --> S/PDIF, I2S or PWM slot 2 (data: GPIO 8 default, RP2350)
    +-- Out 7-8 --> S/PDIF, I2S or PWM slot 3 (data: GPIO 9 default, RP2350)
    +-- Out 1-8 --> ADAT output mirror    (data: GPIO 12 default, RP2350)
    +-- any pair --> Bluetooth headphones (Pico 2 W, without the delay stage)
```

The subharmonic synth, psychoacoustic bass, tube preamp, loudness, tone, spatializer, and crossfeed stages each run only on the outputs selected in their output mask. A muted output skips its per-output DSP to save CPU.

---

## Hardware Setup

### Flashing the Firmware
1.  Download the latest release UF2 for your board (`DSPi-RP2040-<version>.uf2` or `DSPi-RP2350-<version>.uf2`).
2.  Hold the **BOOTSEL** button on your Pico while plugging it into your computer.
3.  A drive named `RPI-RP2` (or `RP2350`) will appear.
4.  Drag and drop the `.uf2` file onto this drive.
5.  The Pico will reboot and appear as a "Weeb Labs DSPi" audio device.
6.  Download and launch the DSPi Console application to control the DSPi.

### Wiring Guide

All pins below are defaults. Every one of them can be moved in DSPi Console. Optional functions claim no GPIO until they are enabled.

**RP2350 (Pico 2):**

| Function | Pin | Connection |
| :--- | :--- | :--- |
| **S/PDIF Input 1** | `GPIO 5` | S/PDIF receiver output |
| **S/PDIF Inputs 2-4** (optional) | `GPIO 20` / `21` / `22` | Additional S/PDIF receivers |
| **I2S Input data** | `GPIO 1` (pairs 2-4 on `GPIO 2` / `3` / `4`) | ADC or I2S source data |
| **ADAT Input** | No default; set in Console | Optical lightpipe receiver |
| **Output Slot 0** (Out 1-2) | `GPIO 6` | S/PDIF or I2S data, or PWM left |
| **Output Slot 1** (Out 3-4) | `GPIO 7` | S/PDIF or I2S data, or PWM left |
| **Output Slot 2** (Out 5-6) | `GPIO 8` | S/PDIF or I2S data, or PWM left |
| **Output Slot 3** (Out 7-8) | `GPIO 9` | S/PDIF or I2S data, or PWM left |
| **DAC Hardware Mute** (optional) | `GPIO 11` | Active-low DAC mute input |
| **ADAT Output** | `GPIO 12` | Optical lightpipe transmitter |
| **I2S MCK** (optional) | `GPIO 13` | 128× or 256× Fs master clock |
| **I2S BCK** (shared) | `GPIO 14` | Bit clock for I2S outputs and inputs |
| **I2S LRCLK** | `GPIO 15` (always BCK + 1) | Word clock |
| **UART Control** (optional) | `GPIO 16` TX / `GPIO 17` RX | External controller |
| **I2C Control** (optional) | `GPIO 18` SDA / `GPIO 19` SCL | External controller |
| **USB** | `Micro-USB` | Host device (PC/Mac/Mobile Device) |

**RP2040 (Pico):**

| Function | Pin | Connection |
| :--- | :--- | :--- |
| **S/PDIF Input 1** | `GPIO 5` | S/PDIF receiver output |
| **S/PDIF Inputs 2-4** (optional) | `GPIO 20` / `21` / `22` | Additional S/PDIF receivers |
| **I2S Input data** | `GPIO 1` | ADC or I2S source data |
| **Output Slot 0** (Out 1-2) | `GPIO 6` | S/PDIF or I2S data, or PWM left |
| **Output Slot 1** (Out 3-4) | `GPIO 7` | S/PDIF or I2S data, or PWM left |
| **DAC Hardware Mute** (optional) | `GPIO 11` | Active-low DAC mute input |
| **I2S BCK** (shared) | `GPIO 14` | Bit clock for I2S outputs and inputs |
| **I2S LRCLK** | `GPIO 15` (always BCK + 1) | Word clock |
| **UART Control** (optional) | `GPIO 16` TX / `GPIO 17` RX | External controller |
| **I2C Control** (optional) | `GPIO 18` SDA / `GPIO 19` SCL | External controller |
| **I2S MCK** (optional) | `GPIO 21` | 128× or 256× Fs master clock |
| **USB** | `Micro-USB` | Host device (PC/Mac/Mobile Device) |

> **Note:** On RP2040, S/PDIF Input 3 and I2S MCK share GPIO 21 by default. Move one of them if you need both.

> **Warning:** RP2040 and RP2350 input pins are not 5 V tolerant. Use only 3.3 V external devices such as optical receivers.

> **Notes:** S/PDIF input requires either a Toshiba TORX141 optical receiver or a suitable receiver circuit. Possible receiver circuits are described by ST Microelectronics [here](https://www.st.com/resource/en/application_note/an5073-receiving-spdif-audio-stream-with-the-stm32f4f7h7-series-stmicroelectronics.pdf). S/PDIF output requires either a Toshiba TX179 optical transmitter or a simple resistor divider. I2S output is a standard 24-bit-in-32-bit left-justified frame that wires straight into most I2S DACs. PWM output is a logic signal at about 400 kHz on two pins, left and right, and each needs a low-pass filter to become analog audio.

#### PCM1808 ADC Module on Pico 2 (I2S Input)

<img src="Images/pcm1808_pico2_i2s_wiring.svg" alt="Wiring diagram for connecting a PCM1808 ADC module to DSPi firmware on a Raspberry Pi Pico 2" width="100%">

Use the PCM1808 in slave, standard-I2S mode: `MD1 = LOW`, `MD0 = LOW`, and `FMT = LOW`. In DSPi Console, select **I2S** as the input source, set RX data to `GPIO 4`, keep BCK on `GPIO 14` (`GPIO 15` is LRCLK), enable MCK on `GPIO 13`, and set the MCK multiplier to **256x**. That gives the PCM1808 `SCKI/MCLK` frequencies of 11.2896 MHz at 44.1 kHz, 12.288 MHz at 48 kHz, and 24.576 MHz at 96 kHz.

PCM1808 modules vary. Some expose separate `VDD/3V3` and `VCC/5V` pins, while others have a regulator and only expose `VCC`. Follow the module silkscreen for power, keep all digital I/O at 3.3 V logic, and always share ground with the Pico 2.

### Custom Pin Assignments

Every default pin above works out of the box, but each one can be reassigned at runtime through DSPi Console. This is useful when designing custom PCBs or adapting to boards where the default GPIOs are inconvenient.

Pin assignments are saved to flash and restored at boot. GPIOs 23-25 (power control and LED, or the radio) are reserved, and with a radio fitted GPIO 29 too. The firmware refuses a pin that another function is already using. LRCLK is always BCK + 1 because of a PIO side-set constraint.

<img src="Images/toslink.jpg" alt="Toslink optical module wiring" width="49%">  <img src="Images/spdif_converter.jpg" alt="S/PDIF converter wiring" width="49%">

---

## Inputs

One input source is active at a time. Switching sources is done from DSPi Console, a control surface, or an external controller.

*   **USB:** Stereo 16-bit or 24-bit at 44.1, 48, or 96 kHz, selected by the host. On RP2350 the device also offers 4, 6, and 8-channel 16-bit modes and a 4-channel 24-bit mode, all at 48 kHz. Each channel arrives as its own input with its own preamp, PEQ and meter.
*   **S/PDIF (1-4):** Stereo 24-bit PCM at 44.1, 48, or 96 kHz. Input 1 is always available; inputs 2-4 are opt-in and share the same receiver hardware, so only one is live at a time. Off-nominal sources are acquired at lock, and DSPi follows the source clock by trimming its PLL. Channel status bits and LG Sound Sync are decoded. LG Sound Sync volume and mute can optionally drive the DSPi user volume and mute.
*   **I2S, DSPi as clock master:** DSPi generates BCK, LRCLK, and optionally MCK at 44.1, 48, or 96 kHz. The RP2040 takes one stereo pair. The RP2350 takes up to four pairs (8 channels).
*   **I2S, slave mode:** An external master drives BCK and LRCLK. DSPi detects the rate automatically and follows the external clock. The clock pins can be shared with the I2S outputs (unified) or moved to a separate pair (split).
*   **ADAT (RP2350):** 8 channels at 44.1 or 48 kHz, as clock master or slave.

*   **AC-3 and DTS on S/PDIF (RP2350):** Dolby Digital (AC-3) and DTS core streams, DTS CDs included, are decoded to six input channels: left, right, centre, LFE and the two surrounds. Decoding adds 32 ms for AC-3 and 16 ms for DTS at 48 kHz. Dynamic range reduction and the level stored in an AC-3 stream are selectable. A stream that isn't decoded is muted, so it never plays as noise.

Each input source can be given a user-defined name, which is stored on the device rather than in a preset.

### Wireless Inputs

These need a board with a radio: Bluetooth a Pico W or Pico 2 W, AirPlay and VBAN a Pico 2 W. Each has two switches, stored on the device: one allows it as an input, the other (auto switch) lets a device that starts to play take over the input and gives it back afterwards.

*   **Bluetooth:** DSPi appears as a loudspeaker to phones and computers and remembers up to eight of them. The Pico W receives SBC, the Pico 2 W also AAC, aptX and aptX HD. The volume moves together with the phone's. Play, pause and track skip can be sent to the phone from DSPi Console or a control surface, and a display can show title, artist and album.
*   **AirPlay:** DSPi appears as an AirPlay speaker (AirPlay 1). The sender's volume slider moves the DSPi volume.
*   **VBAN:** 16-bit stereo at 44.1 or 48 kHz over UDP port 6980, as sent by Voicemeeter.

---

## Outputs

### S/PDIF and I2S Slots

Each output slot can be switched at runtime between S/PDIF (default), I2S and [PWM](#pwm-slots), independently per slot. The number of slots in use can be chosen too: unused ones stop and free their pins. A single device can drive a mix, for example slot 0 as I2S into a DAC chip and slot 1 as S/PDIF over Toslink to an external receiver.

*   **S/PDIF:** 24-bit with IEC 60958-3 channel status. The biphase-mark encoding runs in PIO.
*   **I2S format:** 24-bit data, left-justified, MSB-first, 32-bit frames. Drop-in to most standard I2S DACs (PCM5102, ES9038Q2M, etc.).
*   **Shared clocks:** All I2S slots share a single BCK/LRCLK pair. LRCLK is always BCK + 1.
*   **Optional MCK:** A 128× or 256× Fs master clock on a configurable GPIO, for DACs that have no internal PLL. Both multipliers work at every sample rate.
*   **Sample alignment:** All slots and the ADAT output start together and stay sample-aligned through rate changes, input switches, preset loads, and pin moves.

The DSP pipeline is identical for all output types. Only the final encoding differs.

### PWM Slots

Any slot can play its stereo pair as PWM on two pins, so an analog output needs no DAC chip, only a filter. A subwoofer can run from a PWM slot too, sample-aligned with the other outputs.

*   **Pins:** Left and right are the two outputs of one PWM slice, for example GPIO 6 and 7. On the default pins the second one belongs to the next slot, so move one of the two first.
*   **Pulse rate:** 384 kHz at 48 and 96 kHz, 396.9 kHz at 44.1 kHz.
*   **Quality:** Low, Medium or High (default), per slot. A higher level sounds cleaner and takes more of Core 1.
*   **Filter:** Each pin needs a 2nd or 3rd-order low-pass. Best results come with a logic gate on a clean supply between pin and filter, because supply noise reaches the output directly.
*   **Latency:** At least 3 ms while any slot is PWM.

PWM replaces the separate PDM subwoofer output of older firmware, which had GPIO 10 and an output channel of its own. PWM has not been tested on RP2040 hardware yet.

### ADAT Output (RP2350)

An 8-channel ADAT lightpipe output that mirrors outputs 1-8, sample-aligned with the S/PDIF and I2S slots. It runs at 44.1 and 48 kHz and suspends itself at 96 kHz.

### Bluetooth Audio Output (Pico 2 W)

Built with `DSPI_BT_SOURCE` (see [Building from Source](#building-from-source)), a Pico 2 W can send one output pair to Bluetooth headphones or a speaker. It uses DSPi's own radio driver, and no BTstack code is included.

*   **Send and receive:** Bluetooth output and Bluetooth input each have a switch of their own, stored on the device, and work at the same time. Switching the output on or off restarts Bluetooth: a connected phone drops, comes back after a few seconds and is told to play on.
*   **The phone's format beside the output:** While the output is on, phones are offered AAC and SBC, not aptX, which breaks up beside it and Wi-Fi. aptX comes back when the output is off.
*   **The web console loads slowly while music plays, on purpose:** This keeps the music free of gaps. See [Control over Wi-Fi and Bluetooth](#control-over-wi-fi-and-bluetooth).
*   **What is sent:** Any one pair: outputs 1-2, 3-4, 5-6 or 7-8, with the matrix, EQ, crossovers and gain of those outputs, but without their delay. The wired outputs keep playing.
*   **Sample rate:** SBC at 44.1 or 48 kHz, following the pipeline. At 96 kHz the headphones stay connected and get silence.
*   **Pairing:** Search, pair, connect, disconnect and forget from DSPi Console, or with `tools/radio/bt_source.py`. One pair of headphones is remembered and reconnects by itself when it is switched on. Headphones that have meanwhile connected to another device, such as the phone itself, do not answer the DSPi: disconnect them there. While a phone plays, headphones that stay away are called twice and then again when the music pauses, because each call interrupts the phone's sound.
*   **Coming from v1.1.6-bt.1:** That version used BTstack and the `REQ_BT` command, which are both gone. Pair your headphones again.
*   **Vendor command:** `RADIO.BT_SOURCE` (0x0D60), described in [`Documentation/commands.md`](Documentation/commands.md). Its SET is taken over USB and Wi-Fi.

### DAC Hardware Mute

An optional active-low GPIO that mutes an external DAC while DSPi restarts its outputs, such as during a preset load or rate change. This hides any click that the DAC itself would make when its clocks stop.

### Output Latency

The output buffering is selectable, trading latency against tolerance of host timing jitter. The options are 0.67, 1, 2, 3, 4 (default), 6, and 8 ms. The 0.67 and 1 ms options apply only to S/PDIF, I2S, and ADAT inputs; on USB, Bluetooth, AirPlay and VBAN they fall back to 2 ms. The minimum is 3 ms while a slot is PWM, and 4 ms while AC-3 or DTS is decoded. Changing the setting causes one brief mute while the outputs restart together.

---

## DSP Features

### Matrix Mixer

The matrix mixer routes the inputs to the outputs. The RP2350 matrix is 8x8. The RP2040 matrix is 2x4. On RP2350, an output the upmixer is routed to drops the upmixer's source rows and takes the upmixer's channels instead. Each crosspoint has:

*   **Enable/Disable:** Route active or inactive.
*   **Gain:** Per-crosspoint gain.
*   **Phase Invert:** Polarity flip for driver alignment.

Each output channel also has:

*   **Enable:** Disabled outputs skip all processing to save CPU.
*   **Gain:** Per-output gain.
*   **Mute:** Soft mute per output.
*   **Delay:** Per-output time alignment.

**Common Configurations:**

| Use Case | Routing | Platform |
|----------|---------|----------|
| Stereo | L→Out1, R→Out2 | Both |
| Stereo + Sub | L→Out1, R→Out2, L+R→Out3 | Both |
| 2-Way Active | L→Out1(tweeter), L→Out3(woofer), R→Out2(tweeter), R→Out4(woofer) | Both |
| 3-Way Active | As above, plus mid-range on Out5-6 | RP2350 |
| 4-Way Active | As above, plus super-tweeter on Out7-8 | RP2350 |

### Parametric Equalization

Every input and every output has 10 PEQ bands. Each band can be set to any of these 14 types. A band can also be bypassed without losing its settings. Every type uses a corner/center **frequency**; **Q** and **gain** apply only where listed.

| Type | Order | Parameters | Description |
|------|-------|------------|-------------|
| Flat | - | - | Bypass; the band does nothing (auto-skipped for zero CPU) |
| Peaking | 2nd | freq, Q, gain | Parametric bell; boost or cut centered on freq, width set by Q |
| Low Shelf | 2nd | freq, Q, gain | Boost/cut everything below freq; Q sets the transition slope |
| High Shelf | 2nd | freq, Q, gain | Boost/cut everything above freq; Q sets the transition slope |
| Low Pass | 2nd | freq, Q | 12 dB/oct rolloff above freq; Q sets corner resonance |
| High Pass | 2nd | freq, Q | 12 dB/oct rolloff below freq; Q sets corner resonance |
| Notch | 2nd | freq, Q | Deep, narrow null at freq; Q sets width |
| All-Pass | 2nd | freq, Q | Flat magnitude; rotates phase 0 to -360 deg (phase / group-delay tool) |
| First-Order All-Pass | 1st | freq | Flat magnitude; rotates phase 0 to -180 deg (-90 deg at freq) |
| First-Order Low Shelf | 1st | freq, gain | Gentle 6 dB/oct low shelf; monotonic, no Q or overshoot |
| First-Order High Shelf | 1st | freq, gain | Gentle 6 dB/oct high shelf; monotonic, no Q or overshoot |
| Linkwitz Transform | 2nd | freq (f0), Q (Q0), gain (fp in Hz), target Q | Replaces a driver's measured sealed-box rolloff (f0, Q0) with a target alignment (fp, Qp) for bass extension; see [PEQ filters](Documentation/Features/peq_filters.md) |
| First-Order Low Pass | 1st | freq | Gentle 6 dB/oct rolloff above freq; -3 dB at freq, no resonance |
| First-Order High Pass | 1st | freq | Gentle 6 dB/oct rolloff below freq; -3 dB at freq, no resonance |

Frequency ranges from 10 Hz to 0.45×Fs; Q from 0.1 to 20. First-order types are single-pole (6 dB/oct) and have no resonance.

On RP2040, all filters use biquad IIR with Q28 fixed-point arithmetic. On RP2350, filters below Fs/7.5 (~6.4 kHz at 48 kHz) use the Cytomic SVF (linear trapezoid) topology for better numerical accuracy at low frequencies, while higher frequencies use a TDF2 biquad. Flat bands (and zero-gain peaking/shelf bands) are automatically bypassed for zero CPU overhead.

**Channel Layout:** Inputs come first in the channel index, then outputs.

| Platform | Inputs | Outputs |
|----------|--------|---------|
| **RP2350** (16 channels) | 0-7 | 8-15 (Out 1-8) |
| **RP2040** (6 channels) | 0-1 | 2-5 (Out 1-4) |

### Crossover Filters

In addition to the parametric bands above, every output channel has 4 dedicated crossover filter bands for building active multi-way speaker and subwoofer systems. Crossover filters are low-pass or high-pass only and are tuned by corner frequency alone. Three families are available:

| Family | Orders | Slopes | Character |
|--------|--------|--------|-----------|
| Linkwitz-Riley (LR) | 2, 4, 6, 8 | 12 / 24 / 36 / 48 dB/oct | -6 dB at the corner; an LP and HP pair at the same frequency sum to flat magnitude. LR4 (24 dB/oct) is the de-facto studio and hi-fi standard. |
| Butterworth (BW) | 1-8 | 6 / 12 / 18 / 24 / 30 / 36 / 42 / 48 dB/oct | -3 dB at the corner; maximally flat passband. BW1 is a gentle 6 dB/oct first-order slope. |
| Bessel (BES) | 2, 4, 6, 8 | 12 / 24 / 36 / 48 dB/oct | Maximally flat group delay for the best transient response and phase behavior. |

Each crossover filter is built from a cascade of up to four biquad sections. On RP2350 the same hybrid rule applies per section. Crossovers exist on output channels only and run before that output's PEQ. A typical 2-way active speaker drives one output through a high-pass crossover (tweeter/mid) and another through a low-pass (woofer); a subwoofer output usually takes a low-pass.

### Per-Input Preamp

Each input channel (8 on RP2350, 2 on RP2040) has its own preamp gain in dB, applied before any other processing. Useful for trimming channel imbalance, attenuating hot inputs ahead of EQ, or matching levels across sources. A legacy single-value command remains for backward compatibility and sets every input to the same value.

### Volume Leveller

A feedforward RMS compressor that keeps perceived volume consistent across content with varying loudness. It runs on the inputs, after input PEQ and before the matrix.

*   **Upward compression:** Boosts content below a -20 dBFS threshold, with a 6 dB soft knee, and leaves louder content untouched. No makeup gain needed.
*   **Channel selection:** A detector mask chooses which inputs drive the gain and an apply mask chooses which inputs receive it. The loudest detector channel sets one shared gain, which preserves the image.
*   **Amount:** 0-100 %, mapping to a ratio of 1:1 to 20:1.
*   **Speed presets:** Slow, medium, and fast attack/release.
*   **Max gain:** A cap on how far quiet content can be lifted (up to 35 dB on RP2350, 18 dB on RP2040).
*   **Silence gate:** Below this level the leveller stops boosting, so it doesn't amplify noise.
*   **Optional lookahead:** 240 samples (5 ms at 48 kHz) for smoother transitions.
*   **Safety limiter:** A smoothed limiter on the boost holds the lifted signal under -3 dBFS. It never cuts content that was already above that level.

The leveller is independent of Loudness Compensation; both can be enabled together.

### Stereo Upmixer (RP2350)

Splits any two input channels into seven full-range channels: the two sources with the centre removed, a centre, a side ambience pair and a back ambience pair. Each channel is routed to one or more outputs with its own trim and polarity, replacing the source pair on those outputs. That covers stereo to 3.0, 5.0 and 7.0, centre fill, dialogue lift, vocal reduction, and backs derived from a 5.1 source's surrounds. It has no LFE output: a subwoofer keeps its plain matrix feed with a low-pass.

*   **Centre:** Passive or adaptive extraction, with strength, width, correlation gate, attack/release, and a presence control.
*   **Ambience:** Passive or adaptive (prediction-residual steering), with delay, an ambience band filter and decorrelation. The back pair arrives a set time after the sides.
*   **Profiles:** Two configurations, each tied to the input channel counts it serves, so one preset can upmix stereo one way and extend 6-channel input another. Changes fade in and out.

### Stereo Spatializer

Changes the apparent width of the stereo image on the output pairs you choose, just before crossfeed. It adds no latency.

*   **Width:** 0 to 200 %, with a separate width for the bass. The mono sum stays untouched.
*   **Crosstalk Cancellation:** For two speakers and one centred listener. It lets sounds appear beyond the speakers, with a narrow sweet spot.

### Headphone Crossfeed

Implements Bauer Stereophonic-to-Binaural (BS2B) crossfeed with a complementary filter design that reduces unnatural stereo separation for headphone listening. Each channel receives a lowpass-filtered, time-delayed mix of the opposite channel, simulating the acoustic crossfeed that occurs with loudspeaker listening. Crossfeed is applied per output pair, selected by a mask (output pair 1 by default). It works in every input mode.

*   **Complementary Design:** Direct path = input - lowpass(input). Guarantees mono signals pass through at unity gain with no coloration.
*   **Interaural Time Delay (ITD):** A first-order all-pass filter adds ~220 µs of delay to the crossfeed path, modeling sound traveling around the head for 60-degree stereo speaker placement. ITD can be independently enabled/disabled.
*   **Presets:**

| Preset | Cutoff | Feed Level | Character |
|--------|--------|------------|-----------|
| Default | 700 Hz | 4.5 dB | Balanced, most popular |
| Chu Moy | 700 Hz | 6.0 dB | Stronger spatial effect |
| Jan Meier | 650 Hz | 9.5 dB | Subtle, natural |
| Custom | 500-2000 Hz | 0-15 dB | User-defined |

### Subharmonic Synthesizer

A dbx 120A-style octave divider that synthesizes new bass an octave below the program material, for subwoofers that can reach lower than the recording does. It runs per output, selected by a mask.

*   **Three bands:** 48-72 Hz generates 24-36 Hz, 72-112 Hz generates 36-56 Hz, and 112-160 Hz generates 56-80 Hz. Each has its own level (-30 dB, which is off, up to +12 dB).
*   **Selectivity:** Respond to all content, percussive content only, or sustained content only.
*   **Sub ceiling:** An optional limit on the synthesized level.
*   **Extras:** A low-frequency boost, linked output pairs, a solo control for setup, and a per-output meter.

### Psychoacoustic Bass

Adds harmonics of the bass so small speakers that can't reproduce the fundamental still sound like they have it (the "missing fundamental" effect). It runs per output, selected by a mask, before the crossover.

*   **Cutoff:** 30-300 Hz.
*   **Harmonics level:** -24 to +12 dB, with drive up to 18 dB.
*   **Character:** Blend from even to odd harmonics.
*   **Original bass level:** Keep or reduce the low band that the speaker can't play.
*   Adds no latency.

### Tube Preamp Emulation

Models a vacuum-tube preamp stage, per output, selected by a mask, before the crossover.

*   **Tube types:** 12AX7, 5751, 12AT7, 12AY7, 12AU7, 6SN7, 6SL7, 6DJ8, EF86, 6SJ7, EL84, EL34, 6L6, 6V6, KT88, 300B, or custom.
*   **Controls:** Drive, bias, asymmetry, hardness, mix, and trim.
*   **Power supply:** Solid-state, GZ34, 5U4, or 5Y3 rectifier, with sag.
*   **Output transformer:** Damping factor and low-frequency resonance.

### Tone Controls

Bass, treble and tilt, up to 12 dB either way, per output, selected by a mask. The loudest end stays at 0 dB and the rest is cut. Besides **Standard** there are two modes after vintage preamplifiers: **Quad 33** (bass and treble) and **Quad 34** (bass lift and step, and a tilt of up to 3 dB).

### Loudness Compensation

Based on the ISO 226:2003 equal-loudness contours. At low listening volumes, the human ear is less sensitive to bass and treble. Loudness compensation applies a volume-dependent low and high shelf to maintain perceived tonal balance at every listening level. It runs per output, selected by a mask (all outputs by default).

*   **Reference SPL:** Configurable (40-100 dB). Set this to the SPL where your system sounds tonally balanced at full volume.
*   **Intensity:** Adjustable from 0-200 % of the standard ISO curve.
*   **Treble:** The high shelf can be switched off, which leaves the bass correction alone.
*   **Tracking:** Follows the user/host volume in 61 steps of 1 dB (-60 to 0 dB). Master volume does not affect it.

### Output Limiter

A brickwall peak limiter on each output, placed after loudness and before delay.

*   **Threshold:** -30 to 0 dB.
*   **Release:** 10-1000 ms.
*   **Lookahead:** 32 samples. While any limiter is enabled, every output gets the same lookahead delay, so outputs stay aligned.
*   **Link groups:** Outputs in the same group share gain reduction, which keeps a stereo pair or a multi-way speaker balanced.

### Volume Controls

DSPi has two volume stages. They multiply together inside each output's gain stage.

*   **User volume:** -60 to 0 dB in 1 dB steps. This is the USB host volume slider, and it can also be set from DSPi Console, a control surface, an external controller, or LG Sound Sync. Loudness compensation follows it.
*   **Master volume:** A device-side ceiling from -127 to 0 dB, with -128 as a true mute. The host slider operates within whatever range master volume permits. It defaults to -20 dB at first boot.

Master volume belongs to the device, so switching presets never moves it. The device starts with the level you last used, or with a fixed level that you choose.

### Spectrum Analyser

A real-time third-octave analyser that can tap any input (after input PEQ) or output (after gain and delay).

*   **Bands:** Third-octave from 10 Hz. 34 bands at 44.1/48 kHz and 37 at 96 kHz.
*   **Engine:** A continuous filter bank for bands up to 200 Hz and a 256 to 1024-point FFT above that. Raw FFT bins are also available.
*   **Range:** -121.5 to +6 dBFS in 0.5 dB steps.

The analyser is off at boot and is never saved.

### Signal Generator

A built-in test signal generator for setting up and measuring a system. It injects after the matrix on the selected outputs and can run with no input streaming.

*   **15 signal types:** Sine, square, white noise, pink noise, log/linear/stepped sweep, impulse, alternating clicks, polarity pulse, tone burst, tone pair (IMD), multitone, inter-sample-peak test, and channel ID.
*   **RAW mode:** Bypasses the per-output DSP so the signal reaches the output untouched.

The generator is never saved and always starts off.

### Channel Links

A link makes a group of input or output channels share chosen settings: EQ bands, crossovers, gain, mute and delay. A change to one channel is made to all of them, and existing differences in gain and delay can be kept. There are up to 12 links, stored in the preset.

---

## Control over Wi-Fi and Bluetooth

A Pico W or Pico 2 W can be controlled without a USB cable. Both ways are off at first and are switched on over USB, in DSPi Console under Settings > Connectivity.

*   **Wi-Fi:** DSPi joins a 2.4 GHz network and takes the same commands as over USB, over UDP port 43715. A control key can be required. DSPi Console finds the device by itself.
*   **Bluetooth:** The same commands over Bluetooth LE, without any network.
*   **One at a time:** One console has control. Another one can take over, and the first is told.
*   **USB only:** The Wi-Fi network and its password, the control settings, erasing the device and the UART and I2C settings.

**Web console (Pico 2 W).** While Wi-Fi control is on, DSPi serves a complete console to any browser in the network. Open `http://` and the device's address, or its name, for example `http://dspi-1a2b.local` (the last four digits of its network address). It needs no other computer and no internet, but it does not work with a control key yet. Firmware updates still need DSPi Console and USB.

> **Loading is slow while music plays over Bluetooth, on purpose.** Wi-Fi and Bluetooth share one radio, and a page loading at full speed makes gaps in the music. So while Bluetooth audio plays, the DSPi sends the page in small pieces and answers its first questions with short pauses. With a phone playing to the DSPi and headphones connected, the page takes about 10 to 15 seconds to load and usually about 2 seconds, at times 4 to 7, to start. While the headphones get only silence, because the DSPi is muted or the phone is not playing, the page takes about 3 to 5 seconds. Without Bluetooth audio, about one second in all. Once the browser has the page, opening it again skips most of the loading.

<img src="Images/web_console_desktop.png" alt="The web console in a desktop browser: response graph, spectrum and equaliser bands" width="100%">

<img src="Images/web_console_phone_eq.png" alt="The web console on a phone: response graph and spectrum of all channels" width="32%"> <img src="Images/web_console_phone_band.png" alt="The web console on a phone: editing one band of the equaliser" width="32%"> <img src="Images/web_console_phone_tube.png" alt="The web console on a phone: the tube modeller" width="32%">

**Own network (Pico 2 W).** Without a router, DSPi can span a Wi-Fi network of its own, encrypted with WPA2. Its name and password are shown in DSPi Console, with codes for a phone to scan. Every device makes its own password. Phones that join are shown a welcome page that leads to the web console at `http://192.168.4.1`. The own network takes the place of the home network, never both, and is off again after a power cycle. As an option it starts by itself when the home network has been missing for 90 seconds.

<img src="Images/own_network_settings.png" alt="DSPi Console for Windows: settings of the device's own Wi-Fi network, with an example password" width="49%"> <img src="Images/own_network_code.png" alt="DSPi Console for Windows: the code a phone scans to join the network, with an example password" width="49%">

---

## Control Surfaces

DSPi can read physical controls wired straight to spare GPIOs, so a finished build can have a front panel without a separate microcontroller. Controls are configured in DSPi Console as up to 16 binding slots.

*   **Inputs:** Buttons (with long press, double press, momentary, and repeat gestures), latching switches, quadrature encoders with acceleration, and pots or faders on the ADC pins.
*   **IR remote:** NEC, RC5, and RC6 decoding, plus a learn mode for unknown remotes.
*   **Indicators:** On/off LEDs, dimmable LEDs, and LED level meters.
*   **Displays:** I2C character LCDs (HD44780 via PCF8574 backpack), character OLEDs (US2066/RW1063), and graphic OLEDs (SSD1306, SH1106), with up to 16 pages.
*   **Aux outputs:** On/off or dimmable GPIO outputs, for example to switch an amplifier.
*   **Targets:** Volume, mute, input source, preset, individual filter and channel parameters, groups of targets, and macros of up to 8 steps.

### Automations

A macro can also run by itself. Each of the 8 automations has up to 3 events that start it, up to 3 conditions that must be true, and up to 8 steps. For example: when DTS is detected, and only if the input is S/PDIF 1, load preset 3. Automations run on the device, without a computer.

See [`control_surfaces_spec.md`](Documentation/Features/control_surfaces_spec.md) for details, and [`automations_spec.md`](Documentation/Features/automations_spec.md) for the automations.

---

## User Presets

DSPi includes a 10-slot preset system that stores complete configurations in flash. A preset is always active; there is no "no preset" state.

*   **10 Preset Slots:** Each slot stores the full DSP state, including preamps, EQ, crossovers, matrix, output gains/mutes/delays, loudness, tone, crossfeed, spatializer, leveller, bass enhancement, tube, upmixer, channel links, and per-channel names. Each preset can also bring back its input source, user volume, master volume and its own wiring.
*   **Names:** Each preset and each channel can be given a name of up to 31 characters.
*   **Startup Configuration:** Choose which preset loads on boot, either a specific slot or whichever slot was last active.
*   **Device settings:** Pins, output types, clocks, output latency, the limiter, decode settings, master volume, and control surfaces belong to the device, and a preset load leaves them alone. They save themselves shortly after a change. By default a save waits three seconds after the last change, and it can be told to wait for silence instead.
*   **Device-wide names:** The device name and the input source names are stored on the device, outside the presets.
*   **Silent switching:** A preset load fades the outputs to silence, restarts them together so they stay sample-aligned, and fades back up. If a DAC hardware mute pin is configured, it is held during the restart.
*   **Bulk Parameter Transfer:** The complete DSP state (5692 bytes) can be read or written in one transfer, or in chunks for Windows' 4 KB control-transfer limit.
*   **Auto-Migration:** Presets saved by older firmware are upgraded transparently on first boot of new firmware.

---

## Developer Reference

### System Architecture

*   **Core 0:** USB, input handling, the input stages of the DSP pipeline, the matrix, outputs 1-2, and control logic.
*   **Core 1 (two modes):**
    *   **EQ Worker Mode:** Runs the per-output DSP for Out 3-8 on RP2350 or Out 3-4 on RP2040, in parallel with Core 0.
    *   **Idle Mode:** When no outputs requiring Core 1 are enabled.
    *   PWM slots are modulated on Core 1 in either mode.
*   **PIO & DMA:** S/PDIF, I2S, and ADAT I/O all run in PIO with DMA, and PWM runs in the hardware PWM slices with DMA. Outputs play from free-running DMA rings, so the output path needs no interrupts.
*   **Code placement:** The firmware runs from flash (XIP), with the audio and USB hot paths pinned in RAM.
*   **Math Engine:**
    *   **RP2040:** 32-bit fixed-point (Q28) processing with hand-optimized ARM assembly for the inner DSP loop.
    *   **RP2350:** Single-precision float pipeline with hardware FPU. Hybrid SVF/biquad EQ: Cytomic SVF for low frequencies (below Fs/7.5), TDF2 biquad above.

### Performance Tuning

Both platforms run at a fixed 307.2 MHz system clock (VCO 1536 MHz / 5 / 1) so audio clock dividers stay integer at every supported sample rate, eliminating sample-rate-dependent clock switching glitches.

| Platform | System Clock | Core Voltage |
|----------|--------------|--------------|
| **RP2040** | 307.2 MHz (overclock) | 1.15 V |
| **RP2350** | 307.2 MHz | 1.15 V |

The RP2040 reaches 307.2 MHz with a slight voltage bump above the 1.10 V nominal. The voltage step is applied before the frequency change. Sample rate changes retune only the audio dividers, never the system clock.

Flash access is also tuned. `PICO_FLASH_SPI_CLKDIV` is set to 6 to keep XIP and erase/program operations safely below the W25Q080's 104-133 MHz spec at this clock. On the RP2350, the QMI register is set at runtime by `firmware/DSPi/flash_clkdiv.c` because the bootrom does not honor the boot2 setting on that platform.

### Control Interfaces

*   **USB vendor interface:** Configuration uses control transfers on **interface 2** (the vendor interface). The device carries Microsoft OS 2.0 descriptors, so Windows binds WinUSB automatically with no driver install. VID:PID is `0x2E8B:0xFEAA`.
*   **Notifications:** The device pushes change events (parameter changes, preset loads, volume, input state, and more) to the host on bulk IN endpoint `0x83`, so a host app never has to poll.
*   **Wi-Fi and Bluetooth LE:** See [Control over Wi-Fi and Bluetooth](#control-over-wi-fi-and-bluetooth). The wire format is described in [`current_architecture.md`](Documentation/current_architecture.md).
*   **UART and I2C:** Both ship disabled and are enabled once over USB. They carry the same command set as USB, except the commands that configure the UART and I2C transports themselves, which are USB-only. UART defaults to 115200 baud 8N1 on GPIO 16/17 and can also push notifications. The I2C target defaults to address `0x42` on GPIO 18/19. See [`control_interfaces_spec.md`](Documentation/Features/control_interfaces_spec.md).

Since firmware 1.1.7 the vendor interface speaks a paged protocol. The page (the subsystem) travels in the high byte of `wIndex`, with the interface number 2 in the low byte. The command number within the page is `bRequest`, `wValue` is only an address (a channel, slot or band), and values go in the payload. One command covers both directions: an IN transfer reads it and an OUT transfer writes it. Actions are zero-length writes. A rejected write STALLs, and the reason is readable from `SYS.LAST_RESULT`. A Pico 2 W build with Bluetooth output has 297 commands in 14 pages, not counting the `DIAG` page of bench builds. They are written `PAGE.NAME` (for example `FILTER.BAND`).

[`Documentation/commands.md`](Documentation/commands.md) is the full reference, and [`Documentation/protocol/dspi_commands.json`](Documentation/protocol/dspi_commands.json) is the machine-readable registry. Each feature's spec under [`Documentation/Features/`](Documentation/Features/) documents its own commands. `tools/dspi_poke/dspi_poke.py` reads and writes any command by name, for example `dspi_poke.py get SYS.PLATFORM`. Firmware 1.1.6 and older used a flat opcode set that 1.1.7 no longer answers. [`Documentation/protocol/legacy_map.json`](Documentation/protocol/legacy_map.json) maps every old opcode to its new command.

**`SYS.PLATFORM`** (page 0x01, command 0x20) returns 7 bytes:

| Byte | Meaning |
|------|---------|
| 0 | Platform (0 = RP2040, 1 = RP2350) |
| 1 | Firmware major version |
| 2 | Legacy packed version: `(minor << 4) \| patch` |
| 3 | Number of output channels (4 on RP2040, 8 on RP2350) |
| 4 | Firmware minor version |
| 5 | Firmware patch version |
| 6 | Beta number (0 = final release) |

### System Telemetry

Telemetry is read as a few fixed structs. Each replaces a group of the old 1.1.6 `GET_STATUS` selectors.

| Command | Page | Cmd | Dir | Address (`wValue`) | Size | Contents |
|---|---|---|---|---|---|---|
| `SYS.SYSTEM_STATUS` | 0x01 | 0x40 | GET | none (0) | GET 16 | u32 clk_sys Hz, u32 sample rate Hz, u16 core mV, i16 temperature (centi-degrees C), u8 CPU0 load, u8 CPU1 load |
| `SYS.USB_AUDIO_STATUS` | 0x01 | 0x41 | GET | none (0) | GET 16 | u32 USB audio packets, u32 USB ring overruns, u32 worst USB packet gap (µs), u8 alt setting, u8 mounted |
| `SYS.BUFFER_STATS` | 0x01 | 0x42 | GET | none (0) | GET 44 | Output ring fill levels and watermarks |
| `SYS.PIPELINE_STATS` | 0x01 | 0x43 | GET | none (0) | GET 24 | u32 output ring underrun episodes, blocks refused by ring admission, lowest ring fill before a write (frames), worst input delivery gap (µs), background job steps over budget |
| `SYS.SPDIF_TX_STATS` | 0x01 | 0x45 | GET | none (0) | GET 24 | u32 USB audio packet gaps of 2 to 50 ms, total output DMA starvations, starvations for slots 0-3 |
| `SYS.STATS_RESET` | 0x01 | 0x4F | SET | none (0) | SET 1 | Bit 0 resets watermarks and worst-gap fields |
| `INPUT.STATUS` | 0x03 | 0x11 | GET | none (0) | GET 12 | u8 source, u8 active input channels, u16 reserved, u32 measured S/PDIF input rate (mHz, 0 = no signal), i32 soft VCXO trim (ppm × 100) |
| `MEAS.LEVELS` | 0x09 | 0x10 | GET | none (0) | GET var | 16-bit peak per channel, CPU0 and CPU1 load, 32-bit clip flags, active input count (19 bytes on RP2040, 39 on RP2350) |
| `MEAS.CLIP_FLAGS` | 0x09 | 0x11 | GET | none (0) | GET 4 | Clip flags, not cleared by the read |
| `MEAS.CLIP_CLEAR` | 0x09 | 0x12 | SET (zero-length) | none (0) | SET 0 | Clears the clip flags |

### Runtime Pin Configuration

**`OUTPUT.PIN`** (page 0x04, command 0x11) moves an output's GPIO. Its address in `wValue` is the pin output, and the GPIO is a 1-byte payload. A GET with the same address returns the current GPIO.

*   RP2350: pin output 0-3 for output slots 0-3.
*   RP2040: pin output 0-1 for output slots 0-1.
*   On a PWM slot this is the left pin. **`OUTPUT.PIN_R`** (command 0x13) sets the right one.
*   Slot pin moves restart all slots together so they stay aligned.
*   On every pin SET command, a pin value of `0xFF` resets that pin to its default. A value of 0 always means GPIO 0.

A refused write STALLs. `SYS.LAST_RESULT` gives the reason.

| Result | Value | Meaning |
|-------------|-------|---------|
| `VC_OK` | 0x00 | Pin change accepted (the write ACKs) |
| `VC_ERR_ADDRESS` | 0x13 | Pin output out of range |
| `VC_ERR_PIN_INVALID` | 0x19 | Pin out of range or reserved, or not a valid PWM pair |
| `VC_ERR_PIN_IN_USE` | 0x1A | Pin already assigned to another function |

### USB Audio Loopback Capture (DSPI_LOOPBACK)

A build-flag-gated capture path for bench measurement and automated verification. When the firmware is compiled with `DSPI_LOOPBACK`, the device exposes a second USB Audio Class 1 function that streams **output slot 0** back to the host as a 2-channel 24-bit recording input at 44.1 or 48 kHz. A host tool can then play a signal into DSPi and record exactly what slot 0 produced. Release builds never include it.

```bash
# Configure once (from the repo root):
cmake -S firmware -B build-rp2040-loopback -DPICO_PLATFORM=rp2040       -DPICO_BOARD=pico  -DDSPI_RADIO=OFF -DDSPI_LOOPBACK=ON
cmake -S firmware -B build-rp2350-loopback -DPICO_PLATFORM=rp2350-arm-s -DPICO_BOARD=pico2 -DDSPI_RADIO=OFF -DDSPI_LOOPBACK=ON

# Build, then flash build-<plat>-loopback/DSPi/DSPi.uf2:
cmake --build build-rp2040-loopback -j
cmake --build build-rp2350-loopback -j
```

*   **Topology:** The capture function is appended after the vendor interface as interfaces 3 and 4, so the existing interfaces keep their numbers. It uses isochronous asynchronous IN endpoint `0x81`.
*   **Tap:** Slot 0's finished samples are copied after all DSP and immediately before the output encoder, so the capture matches slot 0 whether it is S/PDIF or I2S. The tap is read-only and cannot disturb output alignment.
*   **Rate matching:** A servo varies the packet size each USB frame to keep a 1024-frame ring near its target fill, with no resampling.
*   **Glitch counters:** `DIAG.LOOPBACK_STATS` (page 0xF0, command 0x20, 8 bytes, loopback builds only) returns two u32 counters, capture overflows then underruns.

The verification harness uses it directly: `python3 -m tools.dspi_test.run --group audio` plays signals into DSPi, records slot 0, and checks the measured response against the firmware's filter math. See `tools/dspi_test/test_harness.md` for the rig guide and `Documentation/current_architecture.md` ("USB Audio Loopback Capture") for firmware detail.

---

## Building from Source

To build the firmware yourself, you'll need a standard Raspberry Pi Pico C/C++ development environment.

### 1. Install Prerequisites
Ensure you have the following tools installed:
*   **CMake** (3.13 or newer)
*   **Arm GNU Toolchain** (`arm-none-eabi-gcc`, etc.)
*   **Python 3** (for Pico SDK scripts)
*   **Git**

### 2. Clone the Repository
Clone the project recursively to include the Pico SDK and other submodules:
```bash
git clone --recursive https://github.com/luigi-colani/DSPi-BT.git
cd DSPi-BT
```

*If you already cloned without `--recursive`, run:*
```bash
git submodule update --init --recursive
```

### 3. Build the Firmware
You can build for either the **RP2040** (Raspberry Pi Pico) or the **RP2350** (Raspberry Pi Pico 2). Each platform uses its own build directory. Run these from the repository root.

Options A and B are for boards without the wireless module, which `-DDSPI_RADIO=OFF` leaves out. A build for the Pico W or Pico 2 W is made to run on the matching board without the module too: it finds no radio at the start and leaves out what needs one.

**Option A: Build for RP2040 (Pico)**
```bash
cmake -S firmware -B build-rp2040 -DPICO_PLATFORM=rp2040 -DPICO_BOARD=pico -DDSPI_RADIO=OFF
cmake --build build-rp2040 -j
```
*Output:* `build-rp2040/DSPi/DSPi.uf2`

**Option B: Build for RP2350 (Pico 2)**
```bash
cmake -S firmware -B build-rp2350 -DPICO_PLATFORM=rp2350-arm-s -DPICO_BOARD=pico2 -DDSPI_RADIO=OFF
cmake --build build-rp2350 -j
```
*Output:* `build-rp2350/DSPi/DSPi.uf2`

**Option C: Build for the Pico 2 W with Bluetooth output**
```bash
git -C firmware/pico-sdk submodule update --init lib/btstack lib/cyw43-driver
cmake -S firmware -B build-rp2350-bt -DPICO_BOARD=pico2_w -DCMAKE_BUILD_TYPE=Release -DDSPI_BT_SOURCE=ON \
      -DDSPI_RADIO_FW_DIR="$PWD/firmware/pico-sdk/lib/cyw43-driver/firmware"
cmake --build build-rp2350-bt -j
```
*Output:* `build-rp2350-bt/DSPi/DSPi.uf2`. The SBC encoder is Bluedroid's (Apache-2.0), taken from the SDK's `btstack` submodule. `DSPI_BT_SOURCE` is off by default.

Optional CMake flags, all off by default, enable bench instrumentation: `DSPI_LOOPBACK` (USB capture of slot 0), `DSPI_CLOCK_DIAG` (clock diagnostics), and `DSPI_LOOP_PROF` (main-loop profiling).

### 4. Flash the Device
1.  Hold the **BOOTSEL** button on your board while plugging it in.
2.  Drag and drop the generated `.uf2` file onto the `RPI-RP2` (or `RP2350`) drive.

Alternatively, an already-running DSPi can be put into bootloader mode without a button press by sending `SYS.ENTER_BOOTLOADER` (page 0x01, command 0x30, a zero-length write). The DSPi Console application uses this for one-click firmware updates. See [`Documentation/Features/firmware_update.md`](Documentation/Features/firmware_update.md) for the protocol details.

---

## Detailed Specifications

In-depth specs for each subsystem are kept under [`Documentation/Features/`](Documentation/Features/). These are the authoritative source for protocol formats, wire layouts, edge cases, and host-app integration patterns. [`Documentation/current_architecture.md`](Documentation/current_architecture.md) describes how the firmware fits together.

| Feature | Spec |
|---------|------|
| Matrix Mixer | [`matrixmixer_spec.md`](Documentation/Features/matrixmixer_spec.md) |
| PEQ Filters | [`peq_filters.md`](Documentation/Features/peq_filters.md) |
| Band Bypass | [`band_bypass_spec.md`](Documentation/Features/band_bypass_spec.md) |
| Crossover Filters | [`crossover_filters_spec.md`](Documentation/Features/crossover_filters_spec.md) |
| Per-Channel Preamp | [`per_channel_preamp_spec.md`](Documentation/Features/per_channel_preamp_spec.md) |
| Volume Leveller | [`volume_leveller_spec.md`](Documentation/Features/volume_leveller_spec.md) |
| Stereo Upmixer | [`upmixer_spec.md`](Documentation/Features/upmixer_spec.md) |
| Stereo Spatializer | [`stereo_spatializer_spec.md`](Documentation/Features/stereo_spatializer_spec.md) |
| Subharmonic Synthesizer | [`subharmonic_synth_spec.md`](Documentation/Features/subharmonic_synth_spec.md) |
| Psychoacoustic Bass | [`psychoacoustic_bass_spec.md`](Documentation/Features/psychoacoustic_bass_spec.md) |
| Tube Preamp | [`tube_preamp_spec.md`](Documentation/Features/tube_preamp_spec.md) |
| Loudness Compensation | [`loudness_compensation_spec.md`](Documentation/Features/loudness_compensation_spec.md) |
| Tone Controls | [`tone_control_spec.md`](Documentation/Features/tone_control_spec.md) |
| Tone Modes (Quad 33, Quad 34) | [`tone_quad_modes_spec.md`](Documentation/Features/tone_quad_modes_spec.md) |
| Output Limiter | [`output_limiter_spec.md`](Documentation/Features/output_limiter_spec.md) |
| Master Volume | [`master_volume_spec.md`](Documentation/Features/master_volume_spec.md) |
| Spectrum Analyser | [`spectrum_analyser_spec.md`](Documentation/Features/spectrum_analyser_spec.md) |
| Signal Generator | [`test_signals_spec.md`](Documentation/Features/test_signals_spec.md) |
| User Presets | [`user_presets_spec.md`](Documentation/Features/user_presets_spec.md) |
| Saving Settings | [`commands.md`](Documentation/commands.md), "Saving device settings" |
| Silent State Changes | [`silent_state_changes_spec.md`](Documentation/Features/silent_state_changes_spec.md) |
| Multichannel USB Input | [`usb_8ch_input_spec.md`](Documentation/Features/usb_8ch_input_spec.md) |
| Input Switching | [`input_switching_spec.md`](Documentation/Features/input_switching_spec.md) |
| S/PDIF Input | [`SPDIF_input_spec.md`](Documentation/Features/SPDIF_input_spec.md) |
| AC-3 and DTS Decoding | [`ac3_decoding_spec.md`](Documentation/Features/ac3_decoding_spec.md) |
| LG Sound Sync | [`lg_sound_sync_spec.md`](Documentation/Features/lg_sound_sync_spec.md) |
| I2S Input | [`i2s_input_spec.md`](Documentation/Features/i2s_input_spec.md) |
| I2S Slave Input | [`i2s_slave_input_spec.md`](Documentation/Features/i2s_slave_input_spec.md) |
| I2S Clock Pins | [`clock_pins_spec.md`](Documentation/Features/clock_pins_spec.md) |
| ADAT Input | [`adat_input_spec.md`](Documentation/Features/adat_input_spec.md) |
| Input Source Names | [`input_source_names_spec.md`](Documentation/Features/input_source_names_spec.md) |
| Soft VCXO (clock tracking) | [`soft_vcxo_spec.md`](Documentation/Features/soft_vcxo_spec.md) |
| I2S Output | [`i2s_output_spec.md`](Documentation/Features/i2s_output_spec.md) |
| Number of Outputs | [`output_count_spec.md`](Documentation/Features/output_count_spec.md) |
| Master Clock (MCK) | [`master_clock_spec.md`](Documentation/Features/master_clock_spec.md) |
| ADAT Output | [`adat_output_spec.md`](Documentation/Features/adat_output_spec.md) |
| DAC Hardware Mute | [`dac_hardware_mute_spec.md`](Documentation/Features/dac_hardware_mute_spec.md) |
| Core 1 Modes | [`core1_modes_spec.md`](Documentation/Features/core1_modes_spec.md) |
| Control Surfaces | [`control_surfaces_spec.md`](Documentation/Features/control_surfaces_spec.md) |
| Control Surface Displays | [`control_surfaces_display_spec.md`](Documentation/Features/control_surfaces_display_spec.md) |
| Control Surface Channel Selection and Macros | [`control_surfaces_macros_spec.md`](Documentation/Features/control_surfaces_macros_spec.md) |
| Control Surface Aux Outputs | [`control_surfaces_aux_spec.md`](Documentation/Features/control_surfaces_aux_spec.md) |
| Automations | [`automations_spec.md`](Documentation/Features/automations_spec.md) |
| UART / I2C Control | [`control_interfaces_spec.md`](Documentation/Features/control_interfaces_spec.md) |
| Bluetooth LE Control | [`ble_control_spec.md`](Documentation/Features/ble_control_spec.md) |
| Wireless Inputs | [`wireless_sources_spec.md`](Documentation/Features/wifi_bluetooth/wireless_sources_spec.md) |
| Notifications | [`notification_protocol_v2_spec.md`](Documentation/Features/notification_protocol_v2_spec.md) |
| Device Identification | [`device_identification_spec.md`](Documentation/Features/device_identification_spec.md) |
| Device Name | [`device_name_spec.md`](Documentation/Features/device_name_spec.md) |
| Firmware Versioning | [`firmware_versioning_spec.md`](Documentation/Features/firmware_versioning_spec.md) |
| Peak / Clip Metering | [`peak_clip_metering_spec.md`](Documentation/Features/peak_clip_metering_spec.md) |
| Buffer Statistics | [`buffer_statistics_spec.md`](Documentation/Features/buffer_statistics_spec.md) |
| S/PDIF DMA Starvation | [`spdif_starvation_spec.md`](Documentation/Features/spdif_starvation_spec.md) |
| USB Error Diagnostics | [`usb_errors_spec.md`](Documentation/Features/usb_errors_spec.md) |
| Firmware Update via USB | [`firmware_update.md`](Documentation/Features/firmware_update.md) |

---

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
