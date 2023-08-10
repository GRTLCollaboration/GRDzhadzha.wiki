# Boosted BH with a complex scalar field example

This is an example in which a complex scalar field evolves around a black hole that is boosted in the x direction. It is essentially the set up used to measure the dynamical friction in the relativistic study [here](https://inspirehep.net/literature/2660885). 

It includes diagnostics that measure the fluxes of energy and linear momentum at a given radius that can be reconciled to the dynamical friction effects and the gain in energy and momentum of the spacetime.
These variables are calculated and output throughout the simulations and can be a very good consistency and resolution check.
If the simulations are correct, the time-integrated quantities should agree, as shown in the plots below.

The conservation of linear momentum:

![Momentum_conservation](https://github.com/GRChombo/GRChomboFixedBackground/assets/22348794/18aab578-8193-4c8f-b698-544d33050358)

and of the energy:

![Boost_energy_conservation](https://github.com/GRChombo/GRChomboFixedBackground/assets/22348794/444871b3-840a-411d-9168-915746bcc1bf)

These were plotted using the script [plot_conservation.py](https://github.com/GRChombo/GRChomboFixedBackground/blob/katy_amends/Examples/BoostedBHComplexScalar/plot_conservation.py)
and with the parameters as specified in the [params.txt](https://github.com/GRChombo/GRChomboFixedBackground/blob/katy_amends/Examples/BoostedBHComplexScalar/params.txt) file.

Note that whilst energy is conserved due to the time symmetry of the metric, linear momentum is not because there is no translational symmetry of the metric in the x direction, this is why the latter component has an additional source term, ${\cal S}_x$, (that is in effect the dynamical friction).

# Fixed Kerr BH with a real scalar example

The background is a stationary Kerr solution in Kerr Schild coordinates, and the matter content is a real scalar field that asymptotes to a constant density value (a spatially constant field with a time varying amplitude). It is similar to the set up described in [this work](https://inspirehep.net/literature/1830474).

It includes diagnostics that measure the fluxes of energy and angular momentum at a given radius that can be reconciled to the gain in energy and momentum of the spacetime. Since the background has symmetries in the time and angular directions, these are conserved in the matter sector, which provides a valuable check on the evolution.
