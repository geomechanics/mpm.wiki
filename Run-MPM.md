Note: for the purposes of documentation, `~/mpm/` is used as an example directory where the mpm repository is cloned.

## Steps
### 1. Compile MPM

See [Compiling with Linux](https://github.com/geomechanics/mpm/wiki/Compiling-code-in-Linux), [in ARM-based MacOS](https://github.com/geomechanics/mpm/wiki/Compiling-code-in-ARM-based-MacOS), or [with MPI](https://github.com/geomechanics/mpm/wiki/Advanced-compilation-with-MPI).

Notes:
* Compiling with MPI is required for running MPI or hybrid (MPI + OpenMP), however serial or OpenMP can also run with an MPI compilation.
* Delete the `CMakeCache.txt` in `~/mpm/build/` between compilations, when the settings are changed (e.g. changing to MPI, debug mode, or compiling with/without tests).

### 2. Navigate to the build directory

To run MPM from the terminal, first navigate to the directory where MPM is compiled:
```Shell
cd ~/mpm/build/
```

### 3. Run MPM

To run some example model `mpm.json` from the terminal, with input files located in example folder `~/mpm-simulations/demo/`:

a) Serial:
```Shell
./mpm -f ~/mpm-simulations/demo/ -p 1 -i mpm.json
```
b) Run with OpenMP (e.g., 8 threads):
```Shell
./mpm -f ~/mpm-simulations/demo/ -p 8 -i mpm.json
```
c) Run with MPI (e.g., rank 4):
```Shell
mpirun -n 4 mpm -f ~/mpm-simulations/demo/ -i mpm.json
```
d) Run with hybrid (e.g., rank 4, 2 threads per rank):
```Shell
OMP_NUM_THREADS=2 mpirun -n 4 mpm -f ~/mpm-simulations/demo/ -i mpm.json
```

Notes:
* To run large-deformation models with MPI, set `"nload_balance_steps"` under the analysis object in the `mpm.json` input file (see [Explicit Single Phase MPM wiki page](https://github.com/geomechanics/mpm/wiki/Explicit-Single-Phase-MPM#analysis)). This is the number of steps between rebalancing particles between ranks.