# On-line Particle Size Determination Device

A computer vision system that measures the particle size distribution (PSD) of ore and aggregate on a moving conveyor belt, without contact and without stopping the belt.

This is the B.Tech + M.Tech Dual Degree thesis project of Solomon Khess at the School of Minerals, Metallurgical and Materials Engineering, IIT Bhubaneswar (April 2026).

**[Read the full thesis (PDF)](MTP_Thesis_SolomonKhess.pdf)**

![Particle Size Analyzer v3.2 showing the filtered mask, labeled particles, boundaries and size histogram](https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/gui-results-tab.png)

*The Phase II desktop application. This screenshot is from a separate run, so its numbers differ slightly from the results table below.*

## Why it matters

Rotary kilns that make sponge iron are sensitive to feed size. Too many fines promote accretions on the kiln lining, and oversized coal does not burn completely. Plants usually check size by manual sieving two or three times a shift, so a bad feed can go unnoticed for 4 to 8 hours.

This system takes one measurement per second by default and reports d10, d50, d90 and Span as live values.

## Highlights

- **Two implementations:** a MATLAB GUI (Phase I), then a full rewrite as a multi-threaded Python/PyQt5 application (Phase II).
- **86 to 90 FPS capture at 1080p** over USB 2.0 from a global shutter camera, up from about 5 FPS in Phase I.
- **Modified watershed segmentation** to separate touching particles.
- **Three quality gates** that reject noise, jagged fragments and particles cut off by the frame edge.
- **13 live metrics per analysis**, including size percentiles, spread, circularity, aspect ratio and solidity.
- **Bounded memory** through a rolling buffer of 3,000 analyses, designed for continuous operation.
- **Automatic logging** to Excel, images and text reports.

## How it works

| Step | Method | Purpose |
|---|---|---|
| 1. Greyscale | ITU-R BT.601 weights | Reduce to one luminance channel |
| 2. Even out lighting | CLAHE, 8×8 tiles, clip limit 2.0 | Correct uneven light across the belt |
| 3. Smooth texture | Bilateral filter, σ = 75 | Suppress surface texture, keep edges sharp |
| 4. Binarise | Otsu global threshold | Separate particles from the belt |
| 5. Clean the mask | Morphological closing (5×5 ellipse), hole filling, small-object removal | Seal cracks and drop specks |
| 6. Split touching particles | Modified watershed on the distance transform, h = 2 | Draw boundaries at contact points |
| 7. Apply quality gates | Adaptive noise floor, solidity ≥ 0.85, edge exclusion | Keep only whole, valid particles |
| 8. Measure | Equivalent circular diameter, percentiles, shape descriptors | Produce the PSD |

The noise floor adapts to each image:

$$\theta_{min} = \max(P_2(\text{areas}),\ 75\ \text{px},\ \theta_{user})$$

Each particle's pixel area is converted to a diameter using the calibration constant $k$:

$$D = 2\sqrt{\frac{A_{px} \cdot k}{\pi}}, \qquad k = 0.06595\ \text{mm}^2/\text{pixel}$$

The constant was set with a 25 mm reference circle and checked against 50 mm and 100 mm circles, which agreed within ±2%. It holds only for the camera height used in the thesis.

## Experimental setup

| Conveyor rig | Global shutter camera | Calibration target |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/experimental-setup.jpg" alt="Camera on a tripod above a treadmill conveyor carrying crushed aggregate" width="260"> | <img src="https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/camera.jpg" alt="Close-up of the SVPRO global shutter camera and its lens" width="260"> | <img src="https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/calibration.jpg" alt="Printed card with three white circles lying on the belt under the camera" width="260"> |
| Aggregate on the belt under the camera | SVPRO camera used in Phase II | 25, 50 and 100 mm reference circles |

| Component | Details |
|---|---|
| Camera | SVPRO global shutter, 1080p at 90 FPS, MJPEG over USB |
| Conveyor | Variable-speed treadmill, run at 1 km/h |
| Feeder | Linear electromagnetic vibrating feeder, 4.5 A, to spread particles in a single layer |
| Computer | Windows 10/11 laptop, Intel Core i5/i7, 8 to 16 GB RAM |
| Software | Python 3.10+, OpenCV, scikit-image, SciPy, pandas, PyQt5 |

## Results

Both phases analysed the **same input image** for each material, so the differences come from the algorithm and not the camera.

| Material | Phase | Particles | d10 (mm) | d50 (mm) | d90 (mm) | Span |
|---|---|---:|---:|---:|---:|---:|
| Iron ore, static | I (MATLAB) | 232 | 9.77 | 12.68 | 18.70 | 0.70 |
| Iron ore, static | II (Python) | 189 | 6.47 | 11.74 | 18.88 | 1.06 |
| Construction aggregate, 1 km/h | I (MATLAB) | 93 | 9.65 | 14.69 | 26.12 | 1.12 |
| Construction aggregate, 1 km/h | II (Python) | 41 | 11.08 | 27.27 | 32.05 | 0.77 |

Percentiles are by particle count, and Span = (d90 − d10) / d50.

The aggregate shows the largest change. Phase I counted particles cut off at the frame edge and split some large particles into pieces, which pulled d50 down to 14.69 mm. Phase II gives 27.27 mm, which fits the 20 to 35 mm size of most particles seen in the image.

### Construction aggregate, Phase II

![Phase II aggregate analysis with solid particle shapes and no edge particles](https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/aggregate-phase2.jpg)

### Iron ore, Phase II

![Iron ore analysis: original image, filtered mask, labeled particles and size histogram](https://raw.githubusercontent.com/solomonkhess02/On-line-Particle-Size-Determination-Device-TRL-5-/42fb05d0558f1a9ffd5d084fcf2f6ecf53a80055/docs/images/iron-ore-phase2.jpg)

## Limitations

- Phase II results were checked against visual estimates, not against sieve analysis of the same samples. Paired sieve tests are planned future work.
- Tests ran indoors at a single belt speed of 1 km/h. Dust, steam, vibration and higher speeds have not been tested.
- Overlapping or tightly packed particles can be measured as one, which pushes d50 and d90 upward.
- A single top-view camera cannot see depth, so a small particle resting on a larger one may be missed.

## Technology readiness

The thesis places the system at **TRL 4**, building on earlier TRL 3 work at IIT Bhubaneswar with TATA Steel Long Products Limited. The next step is a pilot in a working plant, with weatherproof enclosures and sieve cross-validation.

## Future work

- Validation at 3 to 5 km/h
- PLC/SCADA integration through Modbus TCP, OPC-UA or MQTT
- Stereo imaging for 3D particle size
- Machine learning to classify particles by material

## Repository contents

| Path | Contents |
|---|---|
| [`MTP_Thesis_SolomonKhess.pdf`](MTP_Thesis_SolomonKhess.pdf) | Full thesis, 74 pages |

The application source code is not in this repository. Key MATLAB and Python excerpts are in Appendices A and B of the thesis.

## Acknowledgements

Supervised by Dr. Venugopal Arumuru, Prof. Brahma Deo and Dr. Ram Krushna Sabat.

Phase I builds on the published results and MATLAB codebase of P. Choudhary, T. Maloo, H. Parida, P. Khatri and P. Chattopadhyay. Full references are in the thesis.

## Citation

> Khess, S. (2026). *On-line Particle Size Determination Device for Industrial Application: TRL IV*. B.Tech and M.Tech thesis, Indian Institute of Technology Bhubaneswar.

## Author

**Solomon Khess**: [GitHub](https://github.com/solomonkhess02) · [LinkedIn](https://www.linkedin.com/in/solomonkhess)
