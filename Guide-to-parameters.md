Although many of the parameters in the params.txt file are self explanatory and commented, this page aims to provide a comprehensive description of all the parameters that are specific to GRChomboFixedBackground.

The GRChombo parameter guide can be found [here](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters).

# Guide to specific parameters

For the purposes of this page, we will refer to the [params.txt](https://github.com/GRChombo/GRChomboFixedBackground/blob/main/Examples/KerrBHScalarField/params.txt) in the current Kerr black hole example.


## Important parameters for fixed backgrounds

   * `regrid_interval   = 0   0   0   0   0   0`
   * `tag_buffer_size = 0`

## Initial Data parameters

* `scalar_mass` = $M \mu$ sets the ratio between the scalar field mass, $\mu$, and the mass of the BH $M$.
* `scalar_amplitude` is the initial the amplitude of the field
* `bh_mass` is the mass parameter of the BH, $M$, usually set to 1.
* `bh_velocity` in the case of a boosted BH, is the velocity of the boost, in units of c.
* `bh_spin` is the BH spin parameter a in the case of a Kerr metric - the dimensionless spin is then a/M.

## Diagnostic extraction parameters
* Set `activate_extraction` = 1 if you wish the integrals to be computed while running your simulations, 0 otherwise (this can also be done in post-processing).
* Setting `write_extraction = 1' will output a file showing the integrand values across the spherical grid at each timestep. This is off by default as it creates a lot of output.

### For volume integrals
The value of the diagnostics variables at radii smaller than 
* `inner_r`

and larger than 
* `outer_r` 

are set to 0.

### For flux (surface) extraction
* `num_extraction_radii` is the number of different radii at which you wish the surface integral to be calculated
* `extraction_radii` are the values at which the fluxes will be calculated, with the defaults set to `inner_r` and `outer_r`

See the guidance at [[Extraction and integration | Extraction and integration]] for more details on the integration of variables and how to change them depending on your problem.