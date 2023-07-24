GRChomboFixedBackground uses a lot of the features and follows a similar design philosophy to [GRChombo](https://github.com/GRChombo/GRChombo/wiki). The key difference is that the matter content is evolved on a background which has an analytic form, rather than one that evolves dynamically. This assumes that the backreaction of the matter onto the metric is negligible, which is a good assumption when its energy density is small compared to the typical energy scales of the curvature of the spacetime. A common example is evolving a scalar field on a fixed Schwarzschild black hole background.

## Current key features in the public code

* Matter evolution - The code calculates the RHS evolution for the matter variables only, assuming a fixed background metric. Rather than assuming a specific form of matter, it is templated over a matter class. The metric values and their derivatives are calculated exactly at each point, whereas the matter fields are evolved with a 4th order Runge-Kutta time integration and their derivatives calculated with the same finite difference stencils used in GRChombo. The matter evolution equations are evolved in the in the BSSN (Baumgarte-Shapiro-Shibata-Nakamura) formalism.

*  Boundary Conditions - GRChomboFixedBackground adopts all the boundary conditions available in the GRChombo:
    - periodic boundary conditions,
    - non periodic boundary conditions that allow outgoing waves (Sommerfeld), holding the boundary values constant (static), extrapolation at linear and zeroth order, and the enforcement of reflective symmetries (e.g., because the domain is symmetric in x -> -x).

* Background metric - currently the available backgrounds in the code are:
    - static Kerr-Schild BH,
    - boosted isotropic Schwarzschild. 

* Matter types - currently the implemented matter types in the public code are a real and a complex scalar field minimally coupled to gravity.
It is straightforward in principle to adapt this to simulate other types of matter, provided that they can be described by fields with a value at each point on the grid, and a well defined evolution equation.

* Diagnostics

    - Tools for extraction of values at a given point on the grid and integration over surfaces - See [[Extraction and integration | Extraction and integration]]. Note that these tools take account of the AMR hierarchy and select data from the highest resolution grid. They also perform an interpolation at up to 4th order where the point does not fall exactly at a cell centre.

    - Мatter energy densities, angular and linear  momenta and fluxes calculation and extraction

    - Diagnostic variables can be implemented separately to the evolution variables and classes written to assign their values and output them to plot files.

* Adaptive Mesh Refinement - GRChombo takes full advantage of modern parallel computing techniques, being built on the Chombo code for the solution of general partial differential equations. Its features include full adaptive mesh refinement (AMR) with block structured Berger-Rigoutsos grid generation which supports non-trivial "many-boxes-in-many-boxes" meshing hierarchies, and massive parallelism through the Message Passing Interface (MPI). However, the tagging of refinement regions here is fixed.