# LTspice

**EC2L104 – Introduction to EDA Tools · IIT Bhubaneswar**

Python scripts and plots for the LTspice exercise (S1 to S7): SPICE modelling of a 65 nm n-MOSFET, parameter studies, a fit to TCAD, and a CMOS inverter.

## What is inside

```
LTspice/
├── Exercises/
│   ├── python/      Q_1.py to Q_7.py
│   └── figures/     generated plots
└── LTSpice_exercises.zip
```

`LTSpice_exercises.zip` is a zipped copy of report

## Python scripts (`Exercises/python/`)

| Script | Exercise | What it does |
|--------|----------|--------------|
| `Q_1.py` | S1: Model card | Computes Leff for L = 65 nm and 70 nm, Weff and Cox from TOXE; compares the drop in Id with the increase in Leff |
| `Q_2.py` | S2: Transfer characteristic | Reads the ID–VG sweeps at VDS = 0.05 V and 1.1 V and plots them on linear and log axes |
| `Q_3.py` | S3: Output characteristic | Reads the ID–VD sweeps at VGS = 0.3, 0.6, 0.9 and 1.5 V, plots them and the output conductance |
| `Q_4.py` | S4: Physics check | Overlays the nominal curve, the UA = UB = 0 curve and the VSAT × 100 curve |
| `Q_5.py` | S5: Parametric variation | Plots the low / nominal / high sweeps for all 14 parameters and builds a summary |
| `Q_6.py` | S6: Approximate match | Compares SPICE runs against the TCAD ID–VG and ID–VD curves and picks the best-fitting runs |
| `Q_7.py` | S7: CMOS inverter | Reads Vin, Vout and supply current and plots the transfer curve, gain and supply current |

The scripts read their data from a `data/` folder next to `python/` (LTspice text exports and the TCAD CSV files). That folder is not in this repository.

## Figures (`Exercises/figures/`)

| Files | Exercise | Contents |
|-------|----------|----------|
| `s2_linear.png`, `s2_log.png` | S2 | Transfer curves on linear and log axes |
| `s3_idvd.png`, `s3_gds.png` | S3 | Output curves and output conductance |
| `s4.png` | S4 | Nominal vs. UA = UB = 0 vs. VSAT × 100 |
| `s5_e01_VTH0.png` | S5, exp 1 | VTH0 sweep |
| `s5_e02_TOXE.png` | S5, exp 2 | TOXE sweep |
| `s5_e03_L.png` | S5, exp 3 | Drawn L sweep |
| `s5_e04_XL.png` | S5, exp 4 | XL sweep |
| `s5_e05_LINT.png` | S5, exp 5 | LINT sweep |
| `s5_e06_W.png`, `s5_e06_W_per_um.png` | S5, exp 6 | W sweep, absolute and per µm |
| `s5_e07_WINT.png` | S5, exp 7 | WINT sweep |
| `s5_e08_NDEP.png` | S5, exp 8 | NDEP sweep |
| `s5_e09_NSD.png` | S5, exp 9 | NSD sweep |
| `s5_e10_XJ.png` | S5, exp 10 | XJ sweep |
| `s5_e11_NGATE.png` | S5, exp 11 | NGATE sweep |
| `s5_e12_U0.png` | S5, exp 12 | U0 sweep |
| `s5_e13_VSAT.png` | S5, exp 13 | VSAT sweep |
| `s5_e14_RDSW.png` | S5, exp 14 | RDSW sweep |
| `s6_overlay.png` | S6 | TCAD (markers) vs. tuned SPICE (lines) |
| `s6_search_best.png` | S6 | Best-fitting parameter runs from the search |
| `s7_vtc.png` | S7 | Inverter Vout vs. Vin |
| `s7_gain.png` | S7 | Inverter gain |
| `s7_idd.png` | S7 | Supply current during the sweep |n
