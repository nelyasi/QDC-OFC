# Emulation of Optically Interconnected Quantum Data Center Topologies for Cost–Fidelity Benchmarking

Code, data and IBM Quantum job IDs for the paper

> **S. N. Elyasi, S. M. Ahmadian, R. Lin, P. Monti**, "Emulation of Optically Interconnected Quantum Data Center Topologies for Cost–Fidelity Benchmarking," *Optical Fiber Communication Conference (OFC) 2026*, paper Tu3K.4. [doi:10.1364/OFC.2026.Tu3K.4](https://doi.org/10.1364/OFC.2026.Tu3K.4)

Chalmers University of Technology · Contact: [elyasi@chalmers.se](mailto:elyasi@chalmers.se) · [ORCID 0009-0008-2562-9039](https://orcid.org/0009-0008-2562-9039)

## Overview

Most studies of quantum networks and quantum data centers (QDCs) rely on classical simulators. This work instead uses a single superconducting quantum processor (IBM Torino) to **emulate distributed QDC topologies**: the chip is partitioned into virtual QPUs, and the optical interconnects between them (transducers and fibre) are modelled with a collisional noise model. Star, ring and line topologies are mapped onto the processor and compared in terms of the **cost–fidelity trade-off** of their interconnects, using remote CNOT gates and distributed GHZ-state preparation.

| Star topology | Ring and line topologies |
|---|---|
| ![Star](torino_star.jpg) | ![Ring and line](torino_ring_line.jpg) |

## Contents

| Path | What it is |
|---|---|
| `Topology.ipynb` | Builds the emulated topologies, the remote-CNOT protocol with transducer and fibre noise, and the circuits run on hardware |
| `Data.ipynb` | Measured results, the IBM Quantum job IDs behind every point, and the figures |
| `results/RCNOT`, `results/RCNOT_CSV` | Remote-CNOT results per topology and noise level (raw JSON and CSV) |
| `results/GHZ`, `results/GHZ_CSV` | Distributed GHZ-state results (raw JSON and CSV) |

Job IDs are kept in the file names and notebooks so every hardware result can be traced back to its IBM Quantum job.

## Requirements

Python 3.10+, `qiskit`, `qiskit-aer`, `qiskit-ibm-runtime`, `qutip`, `numpy`, `matplotlib`.

## Citation

If you use this code or data, please cite the paper (GitHub's **Cite this repository** button gives the same entry):

```bibtex
@inproceedings{Elyasi2026OFC,
  author    = {Elyasi, Seyed Navid and Ahmadian, Seyed Morteza and Lin, Rui and Monti, Paolo},
  title     = {Emulation of Optically Interconnected Quantum Data Center Topologies for Cost--Fidelity Benchmarking},
  booktitle = {Optical Fiber Communication Conference (OFC)},
  year      = {2026},
  pages     = {Tu3K.4},
  doi       = {10.1364/OFC.2026.Tu3K.4}
}
```

## Related work

- QdcEm, the full emulation framework (JOCN 2026): https://github.com/nelyasi/QdcEm
- QNEST, end-to-end simulation of optical quantum data centers (ECOC 2026): https://github.com/nelyasi/QNEST
- All publications: https://nelyasi.github.io/

## Acknowledgements

Supported by the Wallenberg Centre for Quantum Technology (WACQT), Vinnova, the Swedish Research Council (VR) and NQCIS. IBM Quantum access was provided through Chalmers Next Labs.
