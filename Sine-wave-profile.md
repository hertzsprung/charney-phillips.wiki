Taking inspiration from [Untch and Hortal 2004](https://doi.org/10.1256/qj.03.173) (and [Yi and Park 2017](https://doi.org/10.1016/j.jcp.2017.02.067)) I've generated the radiation profile programmatically instead of writing the `constant/radiation` and `constant/radiationf` fields by hand.  This allows me to create a sine wave profile in the single layer of heating:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sineRadiation.png]]

This didn't change anything very much for the `ExnerFoamH` or `ExnerFoamCP` runs, though.  I've also switched the arakawaKonorStripes profile to have a sine wave, too.