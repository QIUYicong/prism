<h1><img src="assets/prism.svg" alt="PRISM" width="328"></h1>

**Physics-Resolved Inference and Screening Meta-framework** for frequency-domain thermoreflectance (FDTR)

PRISM identifies which transport properties an FDTR spectrum can resolve and tests whether they predict the signal at a different length scale.

> **Within one week of the paper’s acceptance for publication**, we will release the PRISM framework and its forward solvers as open-source software here, together with the raw FDTR spectra from our measurements.

## What PRISM adds to FDTR

### Separate transducer and substrate effects

PRISM tracks where each layer absorbs the pump light, couples electron–phonon energy exchange in the metal to nonlocal phonon transport in the substrate, and calculates how the probe weights the resulting temperature fields. The PRISM Agent helps researchers formulate and test the interface conditions that couple these fields.

### Jointly select frequencies and fit parameters with dynamic SVD

A change in thermal conductivity can mask a change in interface conductance. PRISM scales sensitivities by the measured noise at each frequency, selects the window that maximizes the smallest singular value of the joint sensitivity matrix and tests which properties the data can distinguish. After each fit, PRISM recomputes the sensitivities, repeats the window search and retests previously excluded properties.

### Predict across spot sizes without refitting

In Au/Ti/Si, we fitted the Si conductivity and interface parameter with a small spot and held both fixed. The optical two-temperature model with nonlocal heat flow in Si gave the lowest phase prediction error of the models tested on **each of nine independent large-spot spectra**.

### Measure carrier transport in a bare semiconductor film

PRISM separates the direct optical response of carriers from the heat they release as they cool and recombine. With thermal properties constrained by a coated piece of the same Ge/Si wafer, transducerless FDTR phase and amplitude yield **ambipolar diffusivity and interface recombination velocity**.

### Locate a buried thermal-conductivity minimum

Using FDTR spectra at two spot sizes, PRISM reconstructs the **depth-dependent thermal conductivity** of irradiated SiC with a neural operator trained on simulated spectra. The conductivity minimum falls near the lower boundary of the damaged layer.

## PRISM Agent workbench

![PRISM Agent workbench displaying a synthetic FDTR example](assets/workbench.png)

*PRISM Agent workbench. The workbench compares predictions at frequencies withheld from a fit to synthetic FDTR data.*

## Funding

This project was funded by The Hong Kong University of Science and Technology (HKUST).
