---
title: "Real-Time Signal Processing"
aliases:
  - "DSP"
tags:
  - algorithm
  - signal-processing
  - fft
  - fir
  - iir
  - nyquist
created: 2026-04-14
---

## 4.3 Real-Time Signal Processing

### Sampling Theorem and Nyquist Frequency

The Nyquist sampling theorem is fundamental to understanding any digital signal processing system. It defines the minimum sampling rate required to capture a signal without losing information.

#### Theorem Statement:

**For a band-limited signal with maximum frequency $f_{max}$, the sampling frequency must satisfy:**

$$\boxed{f_s \geq 2 f_{max}}$$

The minimum sampling frequency is called the **Nyquist frequency**:
$$f_{Nyquist} = 2 f_{max}$$

#### Derivation from Sampling Theory:

When a continuous signal $x(t)$ is sampled at intervals $T_s = 1/f_s$, we create a discrete sequence:

$$x[n] = x(n T_s), \quad n = 0, 1, 2, \ldots$$

In the frequency domain, this sampling creates replicas of the original spectrum at multiples of the sampling frequency. The original spectrum is centered at $f = 0$, and copies appear at $f = \pm f_s, \pm 2f_s$, etc.

For the replicas not to overlap (aliasing), we require:

$$f_{max} \leq \frac{f_s}{2}$$

If this condition is violated, frequencies above $f_s/2$ will be "folded back" into the range $[0, f_s/2]$, creating aliasing errors.

#### Practical Implications for Motor Control:

**Example: 3-Phase PMSM at 6000 RPM**

Electrical frequency:
$$f_e = (P/2) f_m = (4/2) \times \frac{6000}{60} = 2 \times 100 = 200 \text{ Hz}$$

The stator current contains:
- Fundamental: 200 Hz
- 3rd harmonic: 600 Hz
- 5th harmonic: 1000 Hz
- 7th harmonic: 1400 Hz
- (and higher order harmonics due to PWM and nonlinearity)

PWM switching frequency: typically 20 kHz (much higher than harmonics)

To capture all relevant harmonics, we need:
$$f_s > 2 \times f_{PWM} = 2 \times 20000 = 40 \text{ kHz}$$

However, in practice, a lower sampling rate (5-10 kHz) is often sufficient for control purposes, if anti-aliasing filtering removes components above $f_s/2$.

#### Anti-Aliasing Filters:

In practice, we must ensure that no signals exist above $f_s/2$. This is achieved with an analog low-pass filter before the ADC:

$$H_{AA}(s) = \frac{\omega_c}{s + \omega_c}$$

with cutoff frequency:
$$f_c = \frac{f_s}{2.5} \text{ to } \frac{f_s}{3}$$

For a 10 kHz sampling rate, $f_c \approx 3-4$ kHz is typical.

---

### Digital Filter Design: FIR vs IIR

Filters are essential in motor control for noise rejection, signal smoothing, and extraction of specific frequency components.

#### FIR (Finite Impulse Response) Filters:

**Characteristics**:
- Output depends only on current and past input samples (not past outputs)
- Always stable (poles at origin in z-plane)
- Linear phase possible (no phase distortion)
- Requires more coefficients for sharp frequency response

**Difference Equation**:

$$y[n] = \sum_{k=0}^{M} b_k x[n-k]$$

where $b_k$ are the filter coefficients and $M$ is the filter order.

**Transfer Function in Z-Domain**:

$$H(z) = \sum_{k=0}^{M} b_k z^{-k}$$

**Example: 3-Tap Moving Average Filter**

$$y[n] = \frac{1}{3}(x[n] + x[n-1] + x[n-2])$$

Coefficients: $b_0 = b_1 = b_2 = 1/3$

Implementation:

```cpp
float movingAverageFIR(float currentSample, float history[3]) {
  float output = (currentSample + history[0] + history[1]) / 3.0;
  // Shift history
  history[1] = history[0];
  history[0] = currentSample;
  return output;
}
```

#### IIR (Infinite Impulse Response) Filters:

**Characteristics**:
- Output depends on current/past inputs AND past outputs
- Can be unstable if poles outside unit circle in z-plane
- More efficient (fewer coefficients for same frequency response)
- Phase distortion (non-linear phase)

**Difference Equation**:

$$y[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{j=1}^{N} a_j y[n-j]$$

**Transfer Function**:

$$H(z) = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{j=1}^{N} a_j z^{-j}}$$

**Example: First-Order Low-Pass IIR Filter**

The most common filter in motor control is the first-order low-pass:

$$H(s) = \frac{\omega_c}{s + \omega_c}$$

where $\omega_c$ is the cutoff frequency (rad/s).

Converting to discrete time using **bilinear transformation**:

$$s = \frac{2}{T_s} \frac{z-1}{z+1}$$

After substitution and algebraic simplification:

$$H(z) = \frac{\alpha}{1 - (1-\alpha) z^{-1}}$$

where:
$$\alpha = \frac{2\omega_c T_s}{2 + \omega_c T_s}$$

**Difference Equation** (very simple):

$$\boxed{y[n] = \alpha x[n] + (1 - \alpha) y[n-1]}$$

This single equation implements a first-order low-pass filter. The parameter $\alpha$ (0 < α ≤ 1) controls responsiveness:
- α = 1: No filtering (original signal)
- α = 0.1: Heavy filtering (noisy but slow)
- α = 0.5: Moderate filtering

**Implementation in ArduinoCore**:

```cpp
class IIRFilter {
private:
  float y_prev;
  float alpha;
  
public:
  IIRFilter(float cutoff_freq, float sampling_freq) {
    float wc = 2 * M_PI * cutoff_freq;
    float Ts = 1.0 / sampling_freq;
    alpha = (2 * wc * Ts) / (2 + wc * Ts);
    y_prev = 0;
  }
  
  float update(float x) {
    float y = alpha * x + (1 - alpha) * y_prev;
    y_prev = y;
    return y;
  }
};

// Usage
IIRFilter current_filter(2000, 10000);  // 2 kHz cutoff, 10 kHz sampling

void controlISR() {
  float i_measured = readADC();
  float i_filtered = current_filter.update(i_measured);
  // Use i_filtered for control
}
```

#### FIR vs IIR Comparison:

| Property | FIR | IIR |
|----------|-----|-----|
| Stability | Always stable | Can be unstable |
| Computational cost | Higher (more coefficients) | Lower |
| Phase response | Linear (zero distortion possible) | Non-linear (phase lag) |
| Memory usage | More (buffer history) | Less |
| Design complexity | Simpler | More complex |
| Control suitability | Good for signal extraction | Better for noise rejection |

**For motor control**: IIR first-order filters are preferred for their simplicity and low computational cost. FIR filters are used when phase-linear response is critical (e.g., parameter estimation).

---

### Z-Transform Fundamentals

The Z-transform is the discrete-time equivalent of the Laplace transform, enabling digital filter and control system analysis.

#### Z-Transform Definition:

The Z-transform of a discrete signal $x[n]$ is:

$$X(z) = \sum_{n=0}^{\infty} x[n] z^{-n}$$

where $z$ is a complex variable.

Common intuition: $z^{-1}$ represents a one-sample delay.

#### Z-Transform Pairs:

| Signal | Z-Transform |
|--------|-------------|
| $\delta[n]$ (impulse) | $1$ |
| $u[n]$ (unit step) | $\frac{z}{z-1}$ |
| $a^n u[n]$ | $\frac{z}{z-a}$ |
| $n a^n u[n]$ | $\frac{az}{(z-a)^2}$ |

#### Key Properties:

**Linearity**:
$$\mathcal{Z}\{a x_1[n] + b x_2[n]\} = a X_1(z) + b X_2(z)$$

**Time Shift** (delay):
$$\mathcal{Z}\{x[n-k]\} = z^{-k} X(z)$$

**Convolution**:
$$\mathcal{Z}\{x[n] * h[n]\} = X(z) H(z)$$

#### Stability in Z-Domain:

For a discrete-time system with transfer function $H(z) = \frac{B(z)}{A(z)}$:

**Poles** are the roots of $A(z) = 0$ (denominator zeros).

**Stability Criterion**: All poles must lie **inside the unit circle** $|z| < 1$:

$$|z_p| < 1 \text{ for all poles}$$

**Frequency Response**: Substitute $z = e^{j\omega T_s}$ to get frequency response:

$$H(e^{j\omega T_s}) = \left. H(z) \right|_{z=e^{j\omega T_s}}$$

#### Example: Pole Analysis of IIR Low-Pass Filter

For the first-order IIR filter:
$$H(z) = \frac{\alpha}{1 - (1-\alpha) z^{-1}}$$

Rewriting in standard form:
$$H(z) = \frac{\alpha z}{z - (1-\alpha)}$$

**Pole location**: $z_p = 1 - \alpha$

**Stability**: Since $0 < \alpha \leq 1$, we have $0 \leq 1-\alpha < 1$, so $|z_p| < 1$ ✓ (always stable)

**Frequency response** at $z = e^{j\omega T_s}$:

$$H(e^{j\omega T_s}) = \frac{\alpha}{1 - (1-\alpha) e^{-j\omega T_s}}$$

At DC ($\omega = 0$):
$$H(1) = \frac{\alpha}{1 - (1-\alpha)} = 1$$ ✓ (unity gain at DC)

At Nyquist ($\omega = \pi/T_s$):
$$H(e^{j\pi}) = \frac{\alpha}{1 - (1-\alpha)(-1)} = \frac{\alpha}{2 - \alpha}$$

For $\alpha = 0.5$: $H(j\pi) = 0.5$ (−6 dB) at Nyquist.

---

### DFT/FFT: Theory and Computational Complexity

The Fast Fourier Transform is the most important algorithm in digital signal processing, enabling real-time spectral analysis on embedded systems.

#### Discrete Fourier Transform (DFT):

$$\boxed{X[k] = \sum_{n=0}^{N-1} x[n] e^{-j2\pi kn/N}, \quad k = 0, 1, \ldots, N-1}$$

**Interpretation**:
- $X[k]$ = complex amplitude of the frequency component at $f_k = k f_s / N$
- $|X[k]|$ = magnitude of the spectral component
- $\angle X[k]$ = phase of the spectral component

#### FFT Algorithm (Cooley-Tukey):

The FFT reduces computational complexity by exploiting symmetry in the DFT calculation.

**Key Insight**: The DFT can be decomposed recursively by separating even and odd indices:

$$X[k] = \sum_{n \text{ even}} x[n] e^{-j2\pi kn/N} + \sum_{n \text{ odd}} x[n] e^{-j2\pi kn/N}$$

$$= \sum_{m=0}^{N/2-1} x[2m] e^{-j2\pi k(2m)/N} + e^{-j2\pi k/N} \sum_{m=0}^{N/2-1} x[2m+1] e^{-j2\pi km/(N/2)}$$

$$= X_{even}[k] + W_N^k X_{odd}[k]$$

where $W_N^k = e^{-j2\pi k/N}$ is the **twiddle factor**.

This reduces one N-point DFT to two N/2-point DFTs. Recursively applying this gives:

$$\text{Complexity} = O(N \log_2 N)$$

#### Computational Complexity Comparison:

| Algorithm | Complexity | Operations (N=1024) |
|-----------|-----------|-------------------|
| Direct DFT | $O(N^2)$ | 1,048,576 |
| Radix-2 FFT | $O(N \log_2 N)$ | 10,240 |
| Speed improvement | $N / \log_2 N$ | **100× faster** |

For a microcontroller running at 100 MHz with 1 cycle per complex multiply:
- Direct DFT: 10 ms (too slow for real-time)
- FFT: 0.1 ms (acceptable)

#### Worked Example: 8-Point FFT

Consider signal $x[n] = [1, 0, -1, 0, 1, 0, -1, 0]$ (8 samples).

**Direct DFT approach**: Would require $8^2 = 64$ complex multiplications.

**FFT approach** (decomposing into 4-point then 2-point):

Stage 1: Bit-reversal permutation
$$x_0 = x[0] = 1, \quad x_4 = x[1] = 0, \quad x_2 = x[2] = -1, \quad x_6 = x[3] = 0$$
$$x_1 = x[4] = 1, \quad x_5 = x[5] = 0, \quad x_3 = x[6] = -1, \quad x_7 = x[7] = 0$$

Stage 2: 2-point DFT (butterfly operations)
$$X[k] = x[2m] + W_2^k x[2m+1]$$

Continuing recursively through stages would eventually give all 8 frequency components using only ~24 operations.

#### FFT Implementation on MCU (ArduinoCore Example):

For embedded systems, libraries like **ARM CMSIS-DSP** provide optimized FFT implementations:

```cpp
#include "arm_math.h"

#define FFT_SIZE 256
float32_t input[FFT_SIZE];
float32_t output[FFT_SIZE];
arm_rfft_fast_instance_f32 fft_instance;

void setup() {
  // Initialize FFT structure
  arm_rfft_fast_init_f32(&fft_instance, FFT_SIZE);
}

void computeFFT() {
  // Compute real FFT (faster than complex for real signals)
  arm_rfft_fast_f32(&fft_instance, input, output, 0);
  
  // Convert to magnitude
  float32_t magnitude[FFT_SIZE/2];
  for (int k = 0; k < FFT_SIZE/2; k++) {
    float32_t real = output[2*k];
    float32_t imag = output[2*k + 1];
    magnitude[k] = sqrt(real*real + imag*imag) / FFT_SIZE;
  }
}
```

The real FFT (RFFT) is used when the input signal is real-valued (as with motor currents), reducing computation by half.

---

### FFT on ESP32 with ESP-DSP Library

The ESP-DSP library, included with ESP-IDF, provides optimized DSP routines for ESP32 including radix-2 and radix-4 FFT implementations. The library is available in ArduinoCore via direct inclusion of ESP-IDF headers.

**Library Features:**

- **Radix-2 and Radix-4 FFT:** Maximum 4096-point transforms
- **Input format:** Interleaved complex (Re₀, Im₀, Re₁, Im₁, ...) in float32
- **Fixed-point support:** Q1.15 and Q1.31 for lower memory footprint
- **Window functions:** Hann, Blackman, Kaiser for spectral leakage reduction
- **Optimization:** DSP accelerators on ESP32-S3; SIMD on dual-core

**Initialization and Setup:**

Before computing FFT, initialize the radix-2 FFT engine:

```cpp
#include "esp_dsp.h"

#define N 512  // FFT size (power of 2)

dsps_fft2r_init_fc32(NULL, N);  // Initialize for float32, complex
```

**Windowing to Reduce Spectral Leakage:**

Apply Hann window to the input signal before FFT to reduce spectral leakage (smearing of energy across bins):

$$w[n] = 0.5 \left(1 - \cos\left(\frac{2\pi n}{N-1}\right)\right), \quad n = 0, 1, \ldots, N-1$$

```cpp
float window[N];
dsps_wind_hann_f32(window, N);  // Generate Hann window

// Apply window to input signal
for (int i = 0; i < N; i++) {
  y_cf[2*i] *= window[i];      // Real part
  y_cf[2*i+1] *= window[i];    // Imaginary part (initially 0 for real input)
}
```

**FFT Computation:**

The FFT routine expects interleaved complex format and performs in-place computation. After FFT, bit-reversal is required to order the output:

```cpp
// Compute FFT (in-place)
dsps_fft2r_fc32(y_cf, N);

// Bit-reversal permutation
dsps_bit_rev_fc32(y_cf, N);
```

**Magnitude Calculation (dB):**

Convert complex output to magnitude in dB:

$$\text{Magnitude}[k] = 10 \log_{10}\left(\frac{\text{Re}[k]^2 + \text{Im}[k]^2}{N}\right) \quad \text{(dB)}$$

**Frequency Resolution:**

$$\Delta f = \frac{f_s}{N}$$

where $f_s$ is the sampling frequency. For 8 kHz sampling and N=512 points:

$$\Delta f = \frac{8000}{512} = 15.6 \text{ Hz per bin}$$

**Full ArduinoCore Example — FFT and Magnitude Computation:**

```cpp
#include "esp_dsp.h"
#include <math.h>

#define N 512
#define SAMPLE_RATE 8000  // 8 kHz sampling

float y_cf[2 * N];   // Interleaved [Re0, Im0, Re1, Im1, ...]
float mag_db[N/2];   // Output magnitude spectrum (only N/2 useful for real signals)
float window[N];

void setup() {
  Serial.begin(115200);
  
  // Initialize FFT engine
  dsps_fft2r_init_fc32(NULL, N);
  
  // Generate Hann window
  dsps_wind_hann_f32(window, N);
  
  Serial.println("FFT engine initialized");
}

void loop() {
  // Acquire N samples from ADC (example: simplified)
  for (int i = 0; i < N; i++) {
    float sample = (float)analogRead(A0);  // Read 12-bit ADC (0-4095)
    sample = (sample - 2048.0) / 2048.0;   // Center and normalize to [-1, +1]
    
    // Store as real part (imaginary part = 0 initially)
    y_cf[2*i]     = sample * window[i];    // Apply window
    y_cf[2*i + 1] = 0.0;
  }
  
  // Compute FFT
  dsps_fft2r_fc32(y_cf, N);
  
  // Bit-reversal permutation
  dsps_bit_rev_fc32(y_cf, N);
  
  // Compute magnitude spectrum (dB)
  for (int k = 0; k < N/2; k++) {
    float re = y_cf[2*k];
    float im = y_cf[2*k + 1];
    
    float power = (re*re + im*im) / (N*N);  // Normalize by N²
    mag_db[k] = 10.0 * log10f(power + 1e-10);  // Add epsilon to avoid log(0)
  }
  
  // Find peak frequency
  int peak_bin = 0;
  float peak_magnitude = mag_db[0];
  
  for (int k = 1; k < N/2; k++) {
    if (mag_db[k] > peak_magnitude) {
      peak_magnitude = mag_db[k];
      peak_bin = k;
    }
  }
  
  float peak_frequency = (float)peak_bin * SAMPLE_RATE / N;
  
  Serial.print("Peak frequency: ");
  Serial.print(peak_frequency, 1);
  Serial.print(" Hz, Magnitude: ");
  Serial.print(peak_magnitude, 1);
  Serial.println(" dB");
  
  delay(500);  // Process every 500 ms
}
```

**ASCII Spectrum Display (Debug):**

For rapid prototyping, use `dsps_view()` for console-based spectrum visualization (requires configuring ESP-DSP for debug output):

```cpp
// Simple ASCII bar chart of spectrum
void print_spectrum() {
  for (int k = 0; k < N/4; k++) {  // Display first quarter of spectrum
    int bars = (int)((mag_db[k] + 80.0) / 4.0);  // Scale -80 to 0 dB → 0-20 bars
    bars = (bars < 0) ? 0 : (bars > 20) ? 20 : bars;
    
    Serial.print(k * (SAMPLE_RATE / N), 0);
    Serial.print(" Hz: ");
    for (int i = 0; i < bars; i++) Serial.print("█");
    Serial.println();
  }
}
```

---

## See Also

- [[Python Data Analysis for Embedded Systems]]
- [[Clarke Transform]]
- [[Sensorless Algorithms]]
- [[MATLAB-Simulink Model-Based Design]]

