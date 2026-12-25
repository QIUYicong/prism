<h1><img src="assets/prism.svg" alt="PRISM" width="328"></h1>

**Physics-Resolved Inference and Screening Meta-framework** for frequency-domain thermoreflectance (FDTR)

PRISM pairs forward solvers for layered samples with sensitivity analysis. It helps researchers decide which parameters and frequency interval to use when fitting FDTR phase data.

> **Within one week of the paper’s acceptance for publication**, we will release the PRISM framework and its forward solvers as open-source software here, together with the raw FDTR spectra from our measurements.

![PRISM Agent workbench displaying a synthetic FDTR example](assets/workbench.png)

*PRISM Agent workbench. The workbench compares predictions at frequencies withheld from a fit to synthetic FDTR data.*

## Workflow

1. The researcher specifies the layer stack and physical assumptions.
2. PRISM evaluates phase sensitivities and uses the noise-scaled joint sensitivity matrix to assess which parameters a given frequency interval can support.
3. After fitting, PRISM revisits the interval and parameter set.
4. The researcher reviews the results.

## Funding

This project was funded by The Hong Kong University of Science and Technology (HKUST).
