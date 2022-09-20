## Download and Installation
In order to obtain the source code, you will need to clone the repository using git. You need to install [homebrew](https://brew.sh/) if you don't already have it, then you can install git through the following command:
```Shell
brew install git
```

Once git is installed you can clone the code by using this command in a terminal:

```Shell
git clone https://github.com/geomechanics/mpm.git mpm
```
Alternatively, one can go to our [GitHub](https://github.com/geomechanics/mpm), click the green "Code" button, and "Download ZIP" to manually download the compressed `.zip` folder.

## Compile

0. Go to the downloaded mpm folder and run `mkdir build && cd build && cmake -DCMAKE_CXX_COMPILER=g++ -DOpenMP_CXX_FLAGS=-fopenmp=lomp -DOpenMP_CXX_LIB_NAMES="libomp" -DNO_KAHIP=True ..`

1. Run `make clean && make -jN` (where N is the number of cores).

### Compile mpm or mpmtests

* To compile either `mpm`, `mpmtest_unit`, or `mpmtest_small` alone, run `make mpm -jN`, `make mpmtest_unit -jN`,  `make mpmtest_small -jN`  (where N is the number of cores).
