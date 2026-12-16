# Bearing Failure Early Warning from Vibration Data

**Personal project.** A simple, explainable vibration alarm flagged a bearing's outer race failure **55.3 hours before end of life** on NASA's run-to-failure data, and the failure mode was confirmed from first-principles bearing physics.

![Bearing 1 kurtosis alarm](figures/fig_alarm_kurtosis.png)

## Problem
Unplanned bearing failures stop production lines. The question: using only vibration data, how much warning could a simple alarm have given before a bearing failed, and at what cost in false alarms?

## Data
NASA IMS bearing run-to-failure dataset, **Set 2**: 4 Rexnord ZA-2115 bearings on one shaft at 2000 RPM under a 6000 lb radial load. One accelerometer per bearing, 1 s recorded at 20 kHz every 10 minutes, 984 recordings over about 7 days. Bearing 1 failed with an outer race defect; Bearings 2 to 4 survived and serve as a control group.

## Approach
1. **Data quality:** screened every recording and removed 8 sensor dropouts (RMS below 10% of the bearing's median). End of life = last valid Bearing 1 recording (163.5 h).
2. **Health indicators:** RMS, peak, crest factor and kurtosis for every recording and bearing.
3. **Alarm:** threshold = mean + 3σ of a healthy baseline (hours 2 to 26, skipping run-in), triggered by 3 consecutive recordings (30 min) above it, armed only after the baseline. Same rule applied to all 4 bearings.
4. **Diagnosis:** calculated the outer race defect frequency (BPFO) from bearing geometry, then checked it against the envelope spectrum (2 to 8 kHz band-pass, Hilbert envelope, FFT).

## Results
| Alarm indicator | Warning before end of life | False alarm events on healthy bearings (B2 to B4) |
| --- | --- | --- |
| **Kurtosis** | **55.3 h** | **3**, all on B4 in the final 10 h, while B1 was failing violently (most likely transmitted through the shared shaft) |
| RMS | 74.5 h | 13, mostly mid-test (B2 and B4, 109 to 137 h) |

**Chosen indicator: kurtosis.** RMS warns earlier, but its tight threshold trips on slow drift in healthy bearings. Kurtosis responds to impacts rather than overall level, so it stayed quiet on healthy bearings during normal running and still gave 2.3 days of warning.

![Health indicator trends](figures/fig_trends.png)

**Diagnosis:** calculated BPFO = 236.4 Hz and BPFI = 296.9 Hz. At the first alarm, the envelope spectrum shows a harmonic series at about 230, 461, 691 and 921 Hz and nothing at BPFI, consistent with an outer race defect. The 2.5% offset from theory is typical of roller slip under load.

![Envelope spectrum](figures/fig_envelope_spectrum.png)

## How to run
1. Download `IMS.zip` from the [NASA IMS Bearings dataset](https://catalog.data.gov/dataset/ims-bearings), extract `2nd_test` and place the `2nd_test` folder next to the notebook.
2. `pip install -r requirements.txt`
3. Open `bearing_analysis.ipynb` and run all cells. Figures are saved to `figures/`, and the per-recording indicators to `data/features_set2.csv`.

## Limitations and next steps
- One failure in one accelerated test; next step is running the identical alarm on IMS Sets 1 and 3.
- Filter band chosen, not optimized; a kurtogram would select it automatically.
- Bearing geometry taken from the literature, not measured.
- Next: remaining useful life estimate from the post-alarm trend.

## Sources
- Data: J. Lee, H. Qiu, G. Yu, J. Lin, and Rexnord Technical Services, IMS, University of Cincinnati (2007). "Bearing Data Set," NASA Prognostics Data Repository, NASA Ames Research Center. Public, U.S. Government Works.
- Bearing geometry: H. Qiu, J. Lee, J. Lin, G. Yu, "Wavelet filter-based weak signature detection method and its application on rolling element bearing prognostics," *Journal of Sound and Vibration* 289 (2006).

*Personal project by Trimanjit Singh. Not affiliated with NASA, IMS or Rexnord.*
