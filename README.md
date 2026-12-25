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

## Citing the original research

Names such as `SH-STM(F)` identify PRISM modules. The linked papers report the earlier research behind each one. We recommend citing the papers for each module or method you use. When components are used together, combine their citations.

| Module or method | Physics or analysis | Original research |
|---|---|---|
| `SH-STM(F)` | Surface heating and single-temperature Fourier (F) heat flow in multilayers | [Feldman (1999)](https://doi.org/10.1068/htrt171), [Cahill (2004)](https://doi.org/10.1063/1.1819431), [Schmidt et al. (2009)](https://doi.org/10.1063/1.3212673) |
| `VH-STM(F)` | Volumetric Beer–Lambert heating | [Yang et al. (2016)](https://doi.org/10.1063/1.4943176) |
| `OTh-STM(F)` | Multilayer optics, depth-dependent absorption and probe sensitivity | [Guo et al. (2026)](https://doi.org/10.1016/j.mtphys.2026.102018), [Yang et al. (2016)](https://doi.org/10.1063/1.4943176) |
| `OTh-TTM(F)` | Separate electron and lattice temperatures | [Regner et al. (2015)](https://doi.org/10.1063/1.4937995), with [Majumdar and Reddy (2004)](https://doi.org/10.1063/1.1758301) for metal-nonmetal interfaces or [Wilson et al. (2013)](https://doi.org/10.1103/PhysRevB.88.144305) for two-channel models |
| `OTh-STM-CD(F/NF)` | Carrier diffusion and recombination, with temperature- and carrier-induced changes in reflectance | [Song et al. (2024)](https://doi.org/10.1103/PhysRevApplied.21.034044), [Warkander and Wu (2022)](https://doi.org/10.1063/5.0069360) |
| `OTh-TTM(NF)`, `OTh-STM-CD(NF)` | Guyer–Krumhansl (GK) non-Fourier (NF) extension | [Guyer and Krumhansl (1966)](https://doi.org/10.1103/PhysRev.148.766), [Beardo et al. (2020)](https://doi.org/10.1103/PhysRevB.101.075303), [Sendra et al. (2021)](https://doi.org/10.1103/PhysRevB.103.L140301) |
| Inverse analysis | Sensitivity matrices and singular value decomposition (SVD) | [Tu and Ong (2023)](https://doi.org/10.1016/j.ijheatmasstransfer.2023.123949), [Chen and Jiang (2025)](https://doi.org/10.1103/PhysRevApplied.23.044004) |
| DeepONet, if used | Reconstruction of depth-dependent thermal conductivity | [Lu et al. (2021)](https://doi.org/10.1038/s42256-021-00302-5) |

For example, a paper using `OTh-TTM(NF)` could cite Guo et al. for optical transfer, Regner et al. for the two-temperature model, Guyer and Krumhansl for the heat-flux equation, and Beardo et al. for its application to FDTR.

## Funding

This project was funded by The Hong Kong University of Science and Technology (HKUST).
