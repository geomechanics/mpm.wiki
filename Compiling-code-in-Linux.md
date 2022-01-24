## Download and Installation
In order to obtain the source code, you will need to clone the repository using git. You can install git through the following command in Linux Ubuntu:
```Shell
sudo apt-get install git
```

Once git is installed you can fetch the code by using this command in a terminal:

```Shell
git clone https://github.com/geomechanics/mpm.git mpm
```
Alternatively, one can go to our [GitHub](https://github.com/geomechanics/mpm), click the green "Code" button, and "Download ZIP" to manually download the compressed `.zip` folder.

## Compile

0. Go to the downloaded mpm folder and run `mkdir build && cd build && cmake -DCMAKE_CXX_COMPILER=g++ ..`

1. Run `make clean && make -jN` (where N is the number of cores).

> To compile without KaHIP partitioning use `cmake -DNO_KAHIP=True ..`

### Compile mpm or mpmtest

* To compile either `mpm` or `mpmtest` alone, run `make mpm -jN` or `make mpmtest -jN` (where N is the number of cores).

### Compile without tests

To compile without tests run: `mkdir build && cd build && cmake -DMPM_BUILD_TESTING=Off  -DCMAKE_CXX_COMPILER=g++ ..`.

### Compile with MPI

The CB-Geo mpm code can be compiled with `MPI` to distribute the workload across compute nodes in a cluster.

Additional steps to load `OpenMPI` on Fedora:

```
source /etc/profile.d/modules.sh
export MODULEPATH=$MODULEPATH:/usr/share/modulefiles
module load mpi/openmpi-x86_64
```

Compile with OpenMPI (with halo exchange):

```
mkdir build && cd build 
export CXX_COMPILER=mpicxx
cmake -DCMAKE_BUILD_TYPE=Release -DKAHIP_ROOT=~/workspace/KaHIP/ -DHALO_EXCHANGE=On ..
make -jN
```

To enable halo exchange set `-DHALO_EXCHANGE=On` in `CMake`. Halo exchange is a better MPI communication protocol, however, use this only for larger number of MPI tasks (> 4).

### Compile with Ninja build system

This is an alternative to make. 

0. Run `mkdir build && cd build && cmake -GNinja -DCMAKE_CXX_COMPILER=g++ ..`.

1. Run `ninja`

### Compile with Partio viz support

Please include `-DPARTIO_ROOT=/path/to/partio/` in the cmake command. A typical cmake command would look like `cmake -DCMAKE_BUILD_TYPE=Release -DPARTIO_ROOT=~/workspace/partio/ ..`
