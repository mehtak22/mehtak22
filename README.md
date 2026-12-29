### Computational fluid dynamics and scientific machine learning

Ph.D. in Mechanical and Nuclear Engineering. I build large coupled simulation frameworks, validate them against experiments, and train neural networks on the data they produce.

**Research**
* Coupled multiphysics: Monte Carlo neutronics (OpenMC), CFD (OpenFOAM) and DEM (LIGGGHTS) in one framework for a full pebble bed reactor core with 220,848 explicitly positioned pebbles
* CFD: RANS and LES, OpenFOAM C++ development, ANSYS Fluent user defined functions, STAR-CCM+, NekRS on GPUs
* Scientific machine learning: graph neural networks, diffusion and flow matching models with physics constraints, TensorFlow surrogates
* HPC: MPI, OpenMP and Kokkos on Slurm clusters, with automated multi week simulation campaigns

**Publications**
* Pebble dynamics and thermal-fluid analysis of high-temperature gas-cooled pebble bed reactors using DEM and CFD simulations. *Frontiers in Nuclear Engineering* (2026). [doi:10.3389/fnuen.2026.1762086](https://doi.org/10.3389/fnuen.2026.1762086)
* Neutronics analysis on high-temperature gas-cooled pebble bed reactors by coupling Monte Carlo method and discrete element method. *Energies* (2024). [doi:10.3390/en17205188](https://doi.org/10.3390/en17205188)
* Controlling detachment residue via magnetic repulsion force. *Applied Physics Letters* 118, 191601 (2021).
* A study on heat transfer and pressure drop in a turbulent flow regime of thermally insulated and conducting nanofluids. *Journal of Nanofluids* 8(3), 490 to 499 (2019).

**Code**
* [pbr-thermal-fluid-dem-cfd](https://github.com/mehtak22/pbr-thermal-fluid-dem-cfd): DEM of the model reactor and local thermal non-equilibrium CFD of the SANA benchmark (*Frontiers in Nuclear Engineering*, 2026)
* [pbr-neutronics-openmc-dem](https://github.com/mehtak22/pbr-neutronics-openmc-dem): OpenMC model of the 220,848 pebble core, depletion inputs and DEM packing (*Energies*, 2024)

**Tools**
Python (NumPy, SciPy, Pandas, TensorFlow, Keras) · C++ · MATLAB · CMake · OpenFOAM · OpenMC · LIGGGHTS · MOOSE · COMSOL · ParaView
