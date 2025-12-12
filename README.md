# Pulse Oximeter: Heart Rate and SpO₂ Monitor

**STM32 · Embedded C · Analogue Electronics · Verilog (CPLD) · Oct to Dec 2025**

A working prototype of a fingertip pulse oximeter, like the ones used in hospitals. It shines red and infrared light through a finger, measures how much comes back, and works out the **heart rate** and **blood oxygen level (SpO₂)**. The results are shown on an OLED screen and sent to a separate 7-segment display board.

This was a team build. My main parts were the **signal conditioning amplifier**, the **LED control (PWM)**, the **heart rate code (FFT)**, and the **clock divider and 7-segment decoder** on the CPLD.

<p align="center">
  <img src="images/working_demo.gif" alt="The finished device showing live SpO2 and heart rate on the OLED" width="320">
  <img src="images/finger_probe_board.jpg" alt="Amplifier board with the finger probe lit up" width="320">
</p>
<p align="center"><em>Left: the finished device showing live SpO₂ and heart rate. Right: the signal conditioning board with the finger probe connected.</em></p>

---

## At a glance

| | |
|---|---|
| **Hardware** | STM32 Nucleo-L476RG, finger probe (red and IR LEDs + photodiode), MCP6292 op-amps, MOSFET LED drivers, SSD1306 OLED, Altera CPLD, RS-485 transceiver |
| **Software** | Embedded C (STM32CubeIDE, HAL), ARM CMSIS-DSP for the FFT, Verilog for the CPLD |
| **Communication** | I²C (OLED), UART over RS-485 (to the display board) |
| **Key skills** | Analogue circuit design, timers and PWM, ADC sampling, digital signal processing, logic design, team planning and debugging |

---

## How it works

```mermaid
flowchart LR
    A[Finger probe<br/>red + IR LEDs] --> B[Transimpedance<br/>amplifier]
    B --> C[Filter +<br/>second amplifier]
    B -- DC signal --> D[STM32<br/>ADC 1 + ADC 2]
    C -- AC signal --> D
    D --> E[SpO₂ + heart rate<br/>calculation]
    E --> F[OLED screen]
    E -- UART / RS-485 --> G[CPLD board<br/>7-segment display]
    D -. PWM .-> A
```

1. **Light in, current out.** The photodiode gives a tiny current that changes with each heartbeat. A **transimpedance amplifier (TIA)** turns that current into a voltage.
2. **Clean it up.** A filter removes the large steady part of the signal, and a second amplifier boosts the small "pulse" part. This pulse wave is called a **PPG** (photoplethysmography) signal.
3. **Switch the LEDs.** Two timers create **PWM** signals at 80 Hz that turn the red and IR LEDs on one at a time, so one sensor can measure both colours.
4. **Sample both signals.** A third timer triggers two **ADCs** at 1 kHz. One reads the steady (DC) level after the TIA, the other reads the pulse (AC) after the second amplifier. Each sample is sorted into a red or IR buffer depending on which LED is on.
5. **Calculate and display.** Once 512 samples of each are collected, the STM32 works out SpO₂ and heart rate, then updates the OLED and sends the value to the display board.

---

## What I built

### 1. Signal conditioning amplifier
- Designed and built the amplifier stage that turns the weak photodiode signal into a clear PPG waveform that the ADC can read.
- Tested it on a breadboard with an oscilloscope before moving it to the PCB.

<p align="center">
  <img src="images/ppg_scope.jpg" alt="PPG pulse waveforms on an oscilloscope" width="450">
</p>
<p align="center"><em>PPG signals on the oscilloscope. Each bump is one heartbeat.</em></p>

### 2. LED control with linked timers
- Set up **TIM2** and **TIM3** to make two 80 Hz PWM signals (50% duty cycle). TIM3 is triggered by TIM2, so the red and IR LEDs are always out of phase and never on together.
- Fixed a timing mismatch between the PWM and the sampling that was corrupting the OLED output, by checking the waveforms on an oscilloscope and re-tuning the frequencies.

### 3. Heart rate using an FFT
An **FFT** (Fast Fourier Transform) splits a signal into the frequencies it contains. The strongest frequency in the normal heart rate range is the pulse.

<details>
<summary>Code snippet: finding the heart rate</summary>

```c
// Remove the DC level, apply a Hamming window, then run the FFT
arm_rfft_fast_f32(&fft, x, fft_out, 0);

// Only search 0.8 to 3 Hz (48 to 180 BPM)
for (int k = k_min + 1; k <= k_max; k++) {
    if (mag[k] > maxv) { maxv = mag[k]; peak = k; }
}

float bpm = peak * (FS / n) * 60.0f;
```
</details>

The result is then smoothed (80% old value, 20% new value) so the number on screen does not jump around.

### 4. SpO₂ calculation
Oxygen-rich blood absorbs red and IR light differently. Comparing the pulse (AC) and steady (DC) parts of each colour gives a ratio **R**, which maps to an oxygen level.

```c
float R = (ACred / DCred) / (ACir / DCir);
return 110.0f - 25.0f * R;   // clamped to 70 to 100 %
```

### 5. 7-segment display board (CPLD)
- The STM32 sends the reading over **UART**, through an **RS-485** link (a noise-resistant wired standard), to a CPLD board.
- I wrote the **clock divider** and the **LED decoder** in **Verilog**. We first tried drawing the logic gates by hand, but switched to Verilog because it was faster to write and much easier to debug.
- Full write-up and Verilog code: **[CPLD-UART-Display](https://github.com/hqnlin/CPLD-UART-Display)**.

<p align="center">
  <img src="images/display_breadboard.jpg" alt="Display board prototype on breadboard" width="300">
  <img src="images/display_board.jpg" alt="Finished display board showing a reading" width="300">
</p>
<p align="center"><em>Left: the display board prototyped on a breadboard. Right: the finished stripboard version showing a value sent from the STM32.</em></p>

---

## Results

| Part | Outcome |
|---|---|
| PPG signal | Clean red and IR pulse waveforms seen on the oscilloscope |
| Heart rate | Calculated with an FFT and shown live on the OLED |
| SpO₂ | Calculated from the red and IR signals and shown on the OLED |
| Display board | Reading sent over RS-485 and shown on the 7-segment display |
| Setbacks | The first breadboard and PCB failed (loose connections and damaged tracks). We used a replacement PCB to stay on schedule |

---

## What I learned

- **Physical build quality matters.** Our first circuit worked on the bench but failed after it was moved. Good wiring and stress testing are as important as a correct design.
- **Pick the right tool.** Switching from hand-drawn logic gates to Verilog cut errors and saved time.
- **Use the oscilloscope early.** Seeing the PWM and ADC timing side by side was the quickest way to find the display bug.
- **Plan as a team.** We split the work by task, kept a shared Gantt chart and lab notes, and helped each other debug, which kept us on time.
- **Next time** I would document results straight after each session and build a backup test setup from the start.

---

## Repository layout

```
Core/Src/
  main.c         Set-up of timers, ADCs, UART and OLED, plus the main loop
  spo2.c         LED switching, ADC sampling and the SpO₂ calculation
  heart_rate.c   FFT-based heart rate calculation
  seg7_test.c    Sends the reading to the 7-segment display board
  ssd1306*.c     OLED display driver (open-source library)
Spo2.ioc         STM32CubeMX pin and peripheral set-up
images/          Photos used in this README
```

To build it, open the folder in **STM32CubeIDE** and build for the **Nucleo-L476RG**. The CPLD Verilog code is in the [CPLD-UART-Display](https://github.com/hqnlin/CPLD-UART-Display) repository.
