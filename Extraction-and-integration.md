It can be useful to calculate the integrals of certain quantities in a given volume (e.g. energy density) 
or over a surface (energy and linear/angular momentum fluxes).
It is possible to calculate these quantities while the code is running and store their values in small data files at every corse time step. 

In principle one can calculate the volume or surface integral of any of the variables calculated (at least) at every coarse time step. For a lot of problems it is useful to calculate the fluxes of the energy and the linear (in the case of a boosted Schwarzschild BH) or angular (in the case of Kerr) momenta through a given surface. 

## For the flux through a surface integration
The integration variables can be changed in the [FluxExtraction.hpp](Examples/BoostedBHComplexScalar/FluxExtraction.hpp) file in the example folder and the extraction levels and radii are set in the params.txt file.

## For the volume integrals

The volume integrals are calculated in the main .cpp file for the specific example in specificPostTimeStep(). This is where one could change the variables for integration. Note that, in addition, you need to make sure that these variables are set to 0 in-/outside your chosen radii (this is done in ExcisionDiagnostics.hpp).