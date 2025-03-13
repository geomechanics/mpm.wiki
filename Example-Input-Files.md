Many input files include references to direction or dimension. 
* The 2D direction order is `(x|y)` with equivalent number representation `(0|1)`.
* The 3D direction order is `(x|y|z)` with equivalent number representation `(0|1|2)`.
* In both 2D and 3D, the y-direction (direction 1) is typically considered the vertical axis.

## MPM (.json)

For information on the `mpm.json` main input file, visit [this page](https://github.com/geomechanics/mpm/wiki/Explicit-Single-Phase-MPM).

## Mesh (.txt)

The `mesh.txt` file is a **required** input file which gives nodal coordinates followed by nodal connectivity.

## Particles (.txt)

A `particle.txt` file is an **optional** input file which gives initial particle coordinates. The alternative to providing particle coordinates is to use the built-in Gauss point generator. Visit [this page](https://github.com/geomechanics/mpm/wiki/Explicit-Single-Phase-MPM#particles) for information on the Gauss generator.

Each row represents a single particle or material point (MP). Each column contains the coordinate in the associated direction. 

## Particles Volumes (.txt)

`particles-volumes.txt` file is an **optional** input file which gives initial MP volumes. The default is to split the cell volume equally among MPs.

Each row represents a single MP. The first column contains MP ID; the second column contains MP volume.

## Particles Stresses (.txt)

`particles-stresses.txt` file is an **optional** input file which gives the initial MP stresses. The default is zeroed stresses.

Each row represents a single MP. Each of the 6 columns contains a component of the Cauchy stress tensor, according to Voigt convention. The columns are ordered as `(xx|yy|zz|xy|xz|yz)` or, equivalently, `(00|11|22|01|02|12)`.

## Particles Cells (.txt)

`particles-cells.txt` file is an **optional** input file which gives the initial cell location for each MP. If this file is not input, the program will attempt to calculate the initial cell locations, which can be computationally expensive.

Each row represents a single MP. The first column contains MP ID; the second column contains MP volume.

## Entity Sets (.json)

An `entity_sets.json` file is an **optional** input file which provides IDs of particles, nodes, or cells, associated to some entity set ID. The entity set ID can be used to reference the associated particles/nodes/cells for other inputs.

## Boundary Condition Files (.txt)

These file inputs for boundary conditions are **optional**, and are an available alternative to using entity set inputs for certain boundary conditions. See [this page](https://github.com/geomechanics/mpm/wiki/Explicit-Single-Phase-MPM#boundary-conditions) for more information.