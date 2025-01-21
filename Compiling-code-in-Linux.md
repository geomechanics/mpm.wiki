Note: for the purposes of documentation, `~/workspace/<package>/` is used as an example directory where some \<package\> is installed (outside of the mpm folder).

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

0. Go to the downloaded mpm folder and run `mkdir build && cd build && cmake -DCMAKE_CXX_COMPILER=g++ -DNO_KAHIP=True ..`

1. Run `make clean && make -jN` (where N is the number of cores).

Note: check number of cores with `lscpu`

### Compile mpm or mpmtests

To compile either `mpm`, `mpmtest_unit`, or `mpmtest_small` alone, run `make mpm -jN`, `make mpmtest_unit -jN`,  `make mpmtest_small -jN`  (where N is the number of cores).

## Advanced

### Compile with Ninja build system

This is an alternative to make. 

0. Run `mkdir build && cd build && cmake -GNinja -DCMAKE_CXX_COMPILER=g++ ..`.

1. Run `ninja`

### Compile with Partio viz support

Please include `-DPARTIO_ROOT=/path/to/partio/` in the cmake command. A typical cmake command would look like `cmake -DCMAKE_BUILD_TYPE=Release -DPARTIO_ROOT=~/workspace/partio/ ..`
