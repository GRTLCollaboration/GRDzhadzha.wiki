Although many of the parameters in the params.txt file are self explanatory and commented, this page aims to provide a comprehensive description of all the parameters that are specific to GRChomboFixedBackground.

The GRChombo parameter guide can be found [here](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters).

# Guide to specific parameters

For the purposes of this page, we will refer to the [params.txt](https://github.com/GRChombo/GRChomboFixedBackground/blob/main/Examples/KerrBHScalarField/params.txt) in the current Kerr black hole example.


## Filesystem parameters
   * `verbosity` can be set to 0, 1, 2,... . Generally, the higher it is set, the more information is output to the `pout` file from each MPI rank (or just `stdout` if running in serial). GRChombo currently does not do anything different above 2 but the underlying Chombo library may output more up to 5.

## Initial Data parameters
* `scalar_mass` = $M \mu$ sets the ratio between the scalar field mass, $\mu$, and the mass of the BH $M$.
* `scalar_amplitude` is the initial the amplitude of the field
* `bh_mass` is the mass of the BH, $M$, usually set to 1.
* `bh_velocity` in the case of a boosted BH, is the velocity of the boost, in units of c.
* `bh_spin` is the BH spin in the case of a Kerr metric.

## Diagnostic extraction parameters
* Set `activate_extraction` = 1 if you wish the integrals to be computed while running your simulations, 0 otherwise (this can also be done in post-processing).

### For volume integrals
The extraction parameters smaller than 
* `inner_r`

and larger than 
* `outer_r` 

are set to 0.

### For flux (surface) extraction
* `num_extraction_radii` is the number of different radii at which you wish the surface integral to be calculated
* `extraction_levels` = 0 0 are the grid levels, at which the surface integrals are computed
* `extraction_radii` the default is set to `inner_r` and `outer_r`

See the guidance at [[Extraction and integration | Extraction and integration]] for more details on the integrated variables and how to change those, depending on your problem.