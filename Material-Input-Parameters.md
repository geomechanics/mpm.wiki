# Infinitesimal Strain

## Linear Elastic
```JSON
{

    "materials": [
        {
            "id": 0,
            "type": "LinearElastic2D",
            "density": 2000,
            "youngs_modulus": 100e6,
            "poisson_ratio": 0.3
        }
    ]

}
```
* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"LinearElastic2D"` or `"LinearElastic3D"`.
* `"density"` is material density. 
* `"youngs_modulus"` is the constant elastic parameter Young's modulus. 
* `"poisson_ratio"` is the constant elastic parameter Poisson's ratio. 

Associated shear and pressure wave velocities are defined via the relationships given in [1].

## Bingham
```JSON
{

    "materials": [
        {
            "id": 0,
            "type": "Bingham2D",
            "density": 2000,
            "youngs_modulus": 100e6,
            "poisson_ratio": 0.3,
            "tau0": 200,
            "mu": 0.5,
            "critical_shear_rate": 1.0,
            "incompressible": false
        }
    ]

}
```
* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"Bingham2D"` or `"Bingham3D"`.
* `"density"` is material density. 
* `"youngs_modulus"` is the constant elastic parameter Young's modulus. 
* `"poisson_ratio"` is the constant elastic parameter Poisson's ratio. 
* `"tau0"` is the shear yield stress.
* `"mu"` is the constant plastic viscosity.
* `"critical_shear_rate"` is the critical yielding shear rate. 
* `"incompressible"` flag is set `true` for incompressible materials. 

Details of the constitutive equations for non-Newtonian fluids are provided in [2]. The general Bingham model is from [3].

## Newtonian
```JSON
{

    "materials": [
        {
            "id": 0,
            "type": "Newtonian2D",
            "density": 2000,
            "bulk_modulus": 100e6,
            "dynamic_viscosity": 0.5,
            "incompressible": false
        }
    ]

}
```
* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"Newtonian2D"` or `"Newtonian3D"`.
* `"density"` is material density. 
* `"bulk_modulus"` is the constant elastic parameter for fluid bulk modulus.  
* `"dynamic_viscosity"` is fluid dynamic viscosity. 
* `"incompressible"` flag is set `true` for incompressible materials. 


Detaial of the constitutive equations for Newtonian fluids are provided in [2].

## Mohr Coulomb
```JSON
{

    "materials": [
        {
            "id": 0,
            "type": "MohrCoulomb2D",
            "density": 2000,
            "youngs_modulus": 2e7,
            "poisson_ratio": 0.3,
            "friction": 25,
            "dilation": 0,
            "cohesion": 2000,
            "softening": true,
            "residual_friction": 13,
            "residual_dilation": 0,
            "residual_cohesion": 500,
            "peak_pdstrain": 0,
            "residual_pdstrain": 0.05,
            "tension_cutoff": 1000
        }
    ]

}
```
* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"MohrCoulomb2D"` or `"MohrCoulomb3D"`.
* `"density"` is material density. 
* `"youngs_modulus"` is the constant elastic parameter Young's modulus. 
* `"poisson_ratio"` is the constant elastic parameter Poisson's ratio. 
* `"friction"` is the friction angle (in degrees).
* `"dilation"` is the dilation angle (in degrees). 
* `"cohesion"` is the cohesion. 
* `"softening"` flag is set `true` for strain softening material. 
* `"residual_friction"` is the friction angle (in degrees) at the end of softening.
* `"residual_dilation"` is the dilation angle (in degrees) at the end of softening.
* `"residual_cohesion"` is the cohesion at the end of softening. 
* `"peak_pdstrain"` is the plastic deviatoric strain at the start of softening. 
* `"residual_pdstrain"` is the plastic deviatoric strain at the end of softening.
* `"tension_cutoff"` is the tension cutoff strength. 

Flow potential and other model details are provided in [4].

## Modified Cam Clay
```JSON
{

    "materials": [
        {
            "id" : 0,
            "type": "ModifiedCamClay2D",
            "density": 2000,
            "youngs_modulus": 2E7,
            "poisson_ratio": 0.3,
            "ocr": 1,
            "pc0": 6.0E+6,
            "m": 1.07,
            "lambda": 0.11,
            "kappa": 0.008,
            "p_ref": 6.0E+6,
            "e_ref": 0.38,
            "three_invariants": false,
            "subloading": true,
            "subloading_u": 100,
            "bonding": true,
            "mc_a": 1.2E+7,
            "mc_b": 1,
            "mc_c": 1.2E+7,
            "mc_d": 10,
            "s_h": 1,
            "m_degradation": 1,
            "m_shear": 2.4E+9
        }
    ]

}
```

* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"ModifiedCamClay2D"` or `"ModifiedCamClay3D"`. 
* `"density"` is material density. 
* `"youngs_modulus"` is the constant elastic parameter Young's modulus. 
* `"poisson_ratio"` is the constant elastic parameter Poisson's ratio. 
* `"ocr"` is the over consolidation ratio.
* `"pc0"` is the initial preconsolidation pressure.
* `"m"` is the slope of the critical line.
* `"lambda"` is the virgin compression index.
* `"kappa"` is the swell/recompression index.
* `"p_ref"` is the reference effective mean pressure.
* `"e_ref"` is the void ratio based at the reference effective mean pressure.
* `"three_invariants"` flag is set `true` to vary the critical stress ratio based on Lode's angle.
* `"subloading"` flag is set `true` for the subloading option.
* `"bonding"` flag is set `true` for the bonding option.
* `"subloading_u"` is the subloading parameter `u`.
* `"mc_a"` and `"mc_b"` are the paramters `a` and `b`, for dilation part of the bonding preconsolidation pressure.
* `"mc_c"` and `"mc_d"` are the paramters `c` and `d`, for cohesion part of the bonding preconsolidation pressure.
* `"s_h"` is the initial saturation of bonding effect in the range [0,1].
* `"m_degradation"` is the degradation parameter for preconsolidation pressure.
* `"m_shear"` is the bonding parameter for shear modulus.

Further details of the subloading and bonded behavior are provided in [5].

## NorSand
```JSON
{

    "materials": [
        {
            "id" : 0,
            "type" : "NorSand2D",
            "density" : 2000,
            "poisson_ratio" : 0.17,
            "reference_pressure" : 1.0E+5,
            "friction_cs" : 27.0,
            "N" : 0.3,
            "lambda" : 0.3,
            "kappa" : 0.08,
            "gamma" : 1.0,
            "chi" : 3.5,
            "hardening_modulus": 200,
            "void_ratio_initial" : 0.38,
            "p_image_initial" : 3000000,
            "bond_model" : true,
            "p_cohesion_initial" : 1.2E+4,
            "p_dilation_initial" : 2.0E+4,
            "m_cohesion" : 10,
            "m_dilation" : 1,
            "m_modulus" : 100,
            "tolerance" : 1.0E-15    
        }
    ]

}
```

* `"id"` is the material ID corresponding to a subset (or all) of the generated material points.
* `"type"` is either `"NorSand2D"` or `"NorSand3D"`. 
* `"density"` is material density. 
* `"poisson_ratio"` is the constant elastic parameter Poisson's ratio.
* `"reference_pressure"` is set at atmospheric pressure of 100 kPa.
* `"friction_cs"` is the critical state friction angle in degrees.
* `"N"` is the volumetric coupling (dilatancy) parameter. 
* `"lambda"` is the virgin compression index.
* `"kappa"` is the swell/recompression index.
* `"gamma"` is the void ratio at the reference pressure.
* `"chi"` is the dilatancy coefficient.
* `"hardening_modulus"` is the hardening modulus.
* `"void_ratio_initial"` is the initial void ratio.
* `"p_image_initial"` is the initial mean stress image (i.e., the intersection between the yield surface and critical state line).
* `"bond_model"` flag is set `true` for the bonded behavior.
* `"p_cohesion_initial"` is the initial cohesive pressure enhancement. 
* `"p_dilation_initial"` is the initial dilation pressure enhancement.
* `"m_cohesion"` is the cohesive degradation term. 
* `"m_dilation"` is the dilative degradation term.
* `"m_modulus"` is bonded modulus effects of the cohesion and dilation.
* `"tolerance"` is an optional tolerance value for computations such as yield condition, set default as machine epsilon.

General NorSand information is provided in [6,7,8]. Details on the bonded NorSand model are provided in [9].

# Finite Strain
> Coming soon!


# References

[1] Al-Kafaji, I. K. J. (2013). Formulation of a Dynamic Material Point Method (MPM) for Geomechanical Problems. PhD Thesis. University of Stuttgart.

[2] Reddy, J. N. (2014). An Introduction to Nonlinear Finite Element Analysis: with applications to heat transfer, fluid mechanics, and solid mechanics. OUP Oxford.

[3] Beverly, C. R. and Tanner, R. I. (1992). Numerical analysisof three-dimensional Bingham plastic flow. Journal of non-newtonian fluid mechanics 42(1-2), 85-115.

[4] Menetrey, Philippe, and K. J. Willam. "Triaxial failure criterion for concrete and its generalization." Structural Journal 92.3 (1995): 311-318.

[5] Uchida, Shun, Kenichi Soga, and Koji Yamamoto. "Critical state soil constitutive model for methane hydrate soil." Journal of Geophysical Research: Solid Earth 117.B3 (2012).

[6] Jefferies, M. G. (1993). Nor-Sand: a simle critical state model for sand. Géotechnique, 43(1), 91-103.

[7] Jefferies, M., Been K. (2016). "Soil liquefaction: a critical state approach." Second Edition. CRC Press.

[8] Jefferies, M., Shuttle, D. (2011). "On the operating critical friction ratio in general stress states." Géotechnique, 61(8), 709-713. 

[9] Setiasabda, Ezra Y. (2020). “Material point method for large deformation modeling in geomechanics using isoparametric elements.” Ph.D. dissertation, Berkeley, CA: Univ. of California, Berkeley.