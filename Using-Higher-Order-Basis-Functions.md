## GIMP
TBA

## Quadratic BSpline
To run a quadratic BSpline elements: `ED2Q4P2B` (2D) and `ED3H8P2B` (3D), additional settings should be added in the main `.json` file.
```
"mesh": {
          "cell_type": "ED3H8P2B",
          "nonlocal_mesh_properties": {
			"type": "BSPLINE",
			"node_types": [
				{
					"nset_id": 0,
					"dir": 0,
					"type": 1
				},
                               {...}
                         ]
          }
}
```
In the `"nonlocal_mesh_properties"` section the following settings are required:
* `"type"` should be "BSPLINE". 
* `"node_types"` should be defined for each direction {0, 1, 2} for {x, y, z} following this convention:
```
  //! Regular = 0 //Default
  //! LowerBoundary = 1
  //! LowerIntermediate = 2
  //! UpperIntermediate = 3
  //! UpperBoundary = 4
```

Reference:
* Steffen, M., Kirby, R. M., & Berzins, M. (2008). Analysis and reduction of quadrature errors in the material point method (MPM). International journal for numerical methods in engineering, 76(6), 922-948.

## Local Maximum Entropy (LME)
TBA