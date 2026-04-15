---
title: "Python Data Analysis for Embedded Systems"
aliases:
  - "Python Signal Processing"
tags:
  - algorithm
  - python
  - numpy
  - scipy
  - fft
created: 2026-04-14
---

## 4.2 Python Data Analysis for Embedded Systems

### NumPy/SciPy for Signal Processing and FFT Analysis

Python has become essential for embedded systems engineers to prototype, analyze, and validate motor control algorithms before deploying to microcontrollers.

#### NumPy Array Operations:

NumPy provides efficient numerical operations for vectors and matrices:

```python
import numpy as np

# Create time vector
t = np.linspace(0, 1, 1000)  # 1 second, 1000 samples
fs = 1000  # sampling frequency (Hz)

# Create three-phase currents
ia = 10 * np.sin(2 * np.pi * 50 * t)  # Phase A: 50 Hz, 10 A amplitude
ib = 10 * np.sin(2 * np.pi * 50 * t - 2*np.pi/3)  # Phase B: -120°
ic = 10 * np.sin(2 * np.pi * 50 * t - 4*np.pi/3)  # Phase C: -240°

# Clarke Transform (Power-Invariant)
sqrt23 = np.sqrt(2/3)
i_alpha = sqrt23 * (ia - 0.5*ib - 0.5*ic)
i_beta = sqrt23 * (np.sqrt(3)/2 * ib - np.sqrt(3)/2 * ic)

# Complex representation
i_alphabeta = i_alpha + 1j * i_beta
```

**Matrix Operations Example - Park Transform:**

```python
# Rotor angle (assumed known or estimated)
theta_e = 2 * np.pi * 50 * t  # Rotating at 50 Hz

# Park Transform Matrix
cos_theta = np.cos(theta_e)
sin_theta = np.sin(theta_e)

# Using rotation matrix
R_park = np.array([
    [cos_theta, sin_theta],
    [-sin_theta, cos_theta]
])

# Apply to each sample (would be vectorized in practice)
i_d = cos_theta * i_alpha + sin_theta * i_beta
i_q = -sin_theta * i_alpha + cos_theta * i_beta
```

#### FFT Analysis for Spectral Content:

The Fast Fourier Transform (FFT) reveals frequency components in motor current waveforms, useful for diagnosing motor faults or verifying control quality.

**FFT Theory**:

The Discrete Fourier Transform (DFT) decomposes a discrete signal into frequency components:

$$X[k] = \sum_{n=0}^{N-1} x[n] e^{-j 2\pi k n / N}$$

where:
- $k = 0, 1, \ldots, N-1$ (frequency bin index)
- $n = 0, 1, \ldots, N-1$ (time sample index)
- $N$ = total number of samples

The FFT computes this in $O(N \log N)$ operations instead of $O(N^2)$ for direct DFT.

**Frequency Resolution**:

$$f_k = \frac{k \cdot f_s}{N}$$

where $f_s$ is the sampling frequency and $N$ is the number of samples.

For 1000 samples at 10 kHz sampling frequency:
- Frequency spacing: $\Delta f = 10000 / 1000 = 10$ Hz per bin
- Frequency range: 0 to 5 kHz (Nyquist)

**Python FFT Example**:

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.fft import fft, fftfreq

# Motor phase current signal
i_phase = 10 * np.sin(2 * np.pi * 50 * t)  # 50 Hz fundamental
i_phase += 0.5 * np.sin(2 * np.pi * 150 * t)  # 150 Hz harmonic
i_phase += 0.1 * np.random.randn(len(t))  # Noise

# Compute FFT
fft_result = fft(i_phase)
fft_magnitude = np.abs(fft_result) / len(i_phase)  # Normalize
frequencies = fftfreq(len(i_phase), 1/fs)

# Plot one-sided spectrum
plt.figure()
plt.plot(frequencies[:len(frequencies)//2], fft_magnitude[:len(fft_magnitude)//2])
plt.xlabel('Frequency (Hz)')
plt.ylabel('Magnitude (A)')
plt.xlim(0, 500)
plt.grid()
plt.show()
```

**Interpretation**:
- Peak at 50 Hz: Fundamental component
- Peak at 150 Hz (3rd harmonic): Non-linear load or control distortion
- Noise floor: Random fluctuations

#### Power Spectral Density (PSD):

For continuous signals, the one-sided power spectral density is often used:

$$PSD[k] = \frac{|X[k]|^2}{f_s \cdot N}$$

Units: V²/Hz (for voltage) or A²/Hz (for current)

```python
from scipy.signal import welch

# Compute PSD using Welch's method (robust to noise)
frequencies, psd = welch(i_phase, fs=fs, nperseg=256)

plt.semilogy(frequencies, psd)
plt.xlabel('Frequency (Hz)')
plt.ylabel('PSD (A²/Hz)')
plt.grid()
```

---

### Data Pipeline for Embedded Sensor Data

Real-time motor control systems generate large amounts of sensor data (currents, voltages, speeds). A robust data pipeline enables systematic analysis and validation.

#### Data Acquisition Flow:

```
MCU Sensors (3-phase current, voltage, encoder)
         ↓
ADC Sampling (10-20 kHz)
         ↓
SD Card / Flash Storage (or wireless transmission)
         ↓
PC-based Analysis (Python, MATLAB)
         ↓
Post-Processing (filtering, FFT, statistics)
         ↓
Validation Report
```

#### Practical Data Logging Example:

**On MCU (pseudo-code, ArduinoIDE)**:

```cpp
// Circular buffer for data logging
const int BUFFER_SIZE = 10000;  // Store ~1 second at 10 kHz
struct MotorData {
  uint16_t ia, ib, ic;  // 3-phase currents (raw ADC)
  uint16_t speed;        // Encoder speed
  uint32_t timestamp;    // Microseconds
};

MotorData dataBuffer[BUFFER_SIZE];
int bufferIndex = 0;

void loggingISR() {
  // Called at 10 kHz from timer interrupt
  dataBuffer[bufferIndex].ia = analogRead(A0);
  dataBuffer[bufferIndex].ib = analogRead(A1);
  dataBuffer[bufferIndex].ic = analogRead(A2);
  dataBuffer[bufferIndex].speed = encoderSpeed;
  dataBuffer[bufferIndex].timestamp = micros();
  
  bufferIndex = (bufferIndex + 1) % BUFFER_SIZE;
}

void saveDataToSD() {
  // Save buffer to SD card
  File dataFile = SD.open("motor_data.csv", FILE_WRITE);
  for (int i = 0; i < BUFFER_SIZE; i++) {
    dataFile.print(dataBuffer[i].ia);
    dataFile.print(",");
    // ... continue for other fields
  }
  dataFile.close();
}
```

**On PC (Python)**:

```python
import pandas as pd
import numpy as np
from scipy.signal import butter, sosfilt

# Read logged data
data = pd.read_csv('motor_data.csv')

# Convert raw ADC to physical units
ADC_MAX = 4095  # 12-bit ADC
CURRENT_RANGE = 40  # ±20 A

ia_amps = (data['ia'] / ADC_MAX - 0.5) * CURRENT_RANGE
ib_amps = (data['ib'] / ADC_MAX - 0.5) * CURRENT_RANGE
ic_amps = (data['ic'] / ADC_MAX - 0.5) * CURRENT_RANGE

# Clarke Transform
sqrt23 = np.sqrt(2/3)
i_alpha = sqrt23 * (ia_amps - 0.5*ib_amps - 0.5*ic_amps)
i_beta = sqrt23 * (np.sqrt(3)/2 * ib_amps - np.sqrt(3)/2 * ic_amps)

# Low-pass filter to remove noise
sos = butter(2, 5000, 'low', fs=10000, output='sos')
i_alpha_filt = sosfilt(sos, i_alpha)
i_beta_filt = sosfilt(sos, i_beta)

# Statistical analysis
print(f"Mean current (α): {np.mean(i_alpha_filt):.2f} A")
print(f"RMS current (α): {np.sqrt(np.mean(i_alpha_filt**2)):.2f} A")
print(f"Peak current: {np.max(np.abs(i_alpha_filt)):.2f} A")

# FFT analysis
from scipy.fft import fft, fftfreq
fft_result = fft(i_alpha_filt)
freqs = fftfreq(len(i_alpha_filt), 1/10000)
magnitude = np.abs(fft_result) / len(i_alpha_filt)

# Find harmonics (peaks above noise floor)
noise_floor = np.median(magnitude)
harmonic_indices = np.where(magnitude > 5 * noise_floor)[0]
harmonic_freqs = freqs[harmonic_indices]
```

---

## See Also

- [[MATLAB-Simulink Model-Based Design]]
- [[Real-Time Signal Processing]]

