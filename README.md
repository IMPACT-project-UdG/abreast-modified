# abreast-generator

AXTI Breast Shape Template generator.

This folder contains the upstream `abreast-generator` repository integrated as a third-party scientific dependency within this workspace.

## Scope in This Workspace

The module is used to generate synthetic breast-shape geometries and to support feature extraction and parameter studies in the broader compression-optimization workflow.

## Independent Repository

This component is maintained as a **separate GitHub repository** that is integrated into the main compression-optimization framework as a git submodule. For standalone use, development, or contributions, please refer to the independent `abreast-generator` repository.

## Provenance and Credit

The original scientific and software contribution belongs to the upstream authors:

- Marta C. Pinto
- Koen Michielsen
- Ramyar Biniazan
- Steffen Kappler
- Ioannis Sechopoulos

Reference publication:

Marta C. Pinto, Koen Michielsen, Ramyar Biniazan, Steffen Kappler, and Ioannis Sechopoulos. Generative Compressed Breast Shape Model for Digital Mammography and Digital Breast Tomosynthesis. Med Phys (2022). [10.1002/mp.16133](https://doi.org/10.1002/mp.16133)

## Licensing

- Software license: [MIT](abreast/LICENSE)
- Data license: [CC-BY-4.0](data/LICENSE)

## Dependencies

- numpy
- scipy
- tifffile

## Local Change Tracking

Local modifications and integration notes are tracked in [CHANGELOG.md](CHANGELOG.md).

## Usage Notes

This third-party component is not developed as a standalone package in this workspace. It is consumed by local scripts in `src/utils` and notebooks to support reproducible experiments.
