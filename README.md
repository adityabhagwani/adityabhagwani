# Hi, I'm Adi 👋

Electrical and Computer Engineering student at the University of Washington working at the intersection of **machine learning research** and **embedded systems**.

---

## 🔬 Currently Researching

**Coherent Gradients as an Early-Stopping Signal**

Two identically-configured models, trained on independent random halves of the same data — how much their gradients agree with each other, epoch over epoch, turns out to be a learnable, cross-dataset-generalizable signal for exactly when to stop training.

- `h4`: mean cross-twin gradient cosine similarity, averaged across every layer — declines systematically *before* the true validation-performance peak, in a way that's causally exploitable without seeing the future
- Built into a causal (online, no-lookahead) detector: a `HistGradientBoostingRegressor` on 14 features, evaluated strictly forward-in-time
- Locked and validated, held-out, across 10 real-world and synthetic datasets spanning 8–81 input features and 2 orders of magnitude in size — including a disclosed out-of-distribution boundary case and two generalization fixes that were tried and failed instructively
- Full write-up, code, and results: 9-chapter narrative documenting the methodology, the detector build, and every negative result along the way, not just the headline numbers

→ [Repository](https://github.com/adityabhagwani/Gradient-Variance-Experiments-2)

This is the second phase of a longer investigation. The first phase compared an *overfit* model's gradients against a separately-*regularized* model's, using the signal to drive a neuron-freezing intervention and a membership-inference-attack/privacy evaluation against DP-SGD — a design that, under closer scrutiny, didn't isolate the effect it was built to measure. That finding motivated the cleaner split-data design above.

→ [Predecessor repository](https://github.com/adityabhagwani/Gradient-Variance-Experiments-1)

---

## 🛠️ Featured Projects

### Curve Optimizer — FFT-Based Post-Processing for Overfit DNNs
A spectral filtering approach that improves a trained DNN's test-set predictions without retraining — by treating the model's output curve as a signal and removing high-frequency noise via a low-pass FFT filter.

- Core insight: an overfit DNN's predictions contain both the true underlying pattern and high-frequency memorisation artefacts; these are spectrally separable, so a hard LPF cutoff in the frequency domain can strip the artefacts without touching the signal
- The DNN is used as an **interpolating device** — queried at a regular time grid to produce a uniformly sampled 1-D curve suitable for FFT, rather than using its predictions on the (irregularly attended) test set directly
- Cutoff frequency selected via a sweep that maximises R² on a held-out window; no labels required during the sweep — only the model's own output
- Validated on four synthetic time-series with increasing complexity (pure lag-1 → staggered multi-lag → AR(1) with coefficient 10 → five-term multi-lag AR at 40% noise) before being applied to a real-world electricity demand forecasting dataset (2020–2024, hourly), where it reduced RMSE by 20 MW and improved R² by 0.007 over the raw DNN
- Identified key limitation: the method requires a 1-D (time-indexed) output curve and cannot extend to higher-dimensional input spaces — sampling a DNN defined over 6+ features at a dense regular grid is computationally intractable (curse of dimensionality), and FFT has no meaningful interpretation on an irregular high-dimensional sample

→ [curve-optimizer](https://github.com/adityabhagwani/Curve-Optimizer)

### Audio-Reactive LED Matrix (ESP32-S3)
Solo embedded systems project: a 300-LED WS2812B matrix (15×20, serpentine wiring) reacting to live audio in real time — hardware, firmware, and signal processing built end-to-end.

- `arduinoFFT` (evaluated against `esp-dsp`) for frequency analysis from a MAX9814 mic
- EMA-based beat detection with min/max normalization, tuned against false-triggering on noise-floor drift
- Three render modes: exponential-decay bass flash, HSV radial frequency map, button-driven lyric display
- Dual-core architecture — audio sampling/FFT on one core, LED rendering/UI input on the other — synchronized via a shared volatile struct rather than FreeRTOS queues, prioritizing low-latency access over queue guarantees given the read/write pattern

→ [`Embedded-Audio-Visualization-System`](https://github.com/adityabhagwani/Embedded-Audio-Visualization-System)

### Sword Strike Classifier — TinyML on IMU Data
CNN pipeline classifying fencing strikes from accelerometer/gyroscope data, built for on-device TinyML deployment. Includes class-imbalance-aware augmentation, z-score normalization, stratified train/val/test splitting, and a separate multi-branch ensemble DNN for activity recognition on the Arduino Nano 33 BLE Sense.

→ [`sword-strike-classifier`](https://github.com/bdh567/sword_strike_classifier)

### TFLite Quantization & Compression Pipelines
INT8 / float16 / dynamic-range quantization, magnitude-based pruning, and knowledge distillation workflows deployed via Edge Impulse to the Arduino Nano 33 BLE Sense — including a UCI HAR activity-recognition pipeline and a fan-monitoring anomaly detection project.

→ [`tinyml-quantization`](https://github.com/adityabhagwani/TF_Lite-Quantization-and-TinyML-Optimization)

---

## 🧰 Tech Stack

**ML / Research** — PyTorch · TensorFlow/Keras · scikit-learn · pandas/NumPy
**Embedded** — ESP32 / ESP32-S3 · Arduino · TFLite Micro · Edge Impulse · RTOS concepts
**Systems** — C/C++ · GDB · Valgrind

---

## 📚 Background

University of Washington — Electrical & Computer Engineering
Coursework spanning TinyML/DNN quantization, embedded systems (ESP32 firmware, sensor interfacing), and systems programming in C.

---

## 📫 Reach Me

- Email: **bhagwani@uw.edu**
- LinkedIn: **linkedin.com/in/adityabhagwani**
- Portfolio: **adityabhagwani.com**
