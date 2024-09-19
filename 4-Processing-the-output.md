## plot/animate the particle output

If your model ran successfully, you'll see a `trajectories.nc` file in <your-config-dir>. Probably the first thing you'll want to do is to do a quick plot of the data. OpenDrift have their own handy function for doing that, as elaborated in a few places in their [documentation]( https://opendrift.github.io/gallery/index.html)

There is a basic function for doing a plot or an animation of your raw output. You can edit the relevant section in your config.py file, and then to do the plot/animation:

python /home/gfearon/code/somisana-opendrift/cli.py plot_particles --config_dir <your-config-dir>
Or to plot the gridded output:

python /home/gfearon/code/somisana-opendrift/cli.py plot_gridded --config_dir <your-config-dir>
But if you want to personalise your plot more, it's best to do your own thing, perhaps based on the plot_particles() and plot_gridded() functions in opendrift_tools/plotting.py...

## Grid the particle output

It is often desirable to go from the Lagrangian particle output to a Eulerian field which shows the particle density, or maybe surface oil thickness in the case of an oil spill. This repo contains a `grid_particles()` function in `somisana-opendrift/opendrift_tools/postprocess.py`) which can be used for calculating the surface oil thickness, stranded oil concentration, or the particle density (which would be applicable to all types of runs, not just oil spills). 

For example, to compute the particle density at every time-step in the output file, you could call the function from your own python script like this:

```sh
from opendrift_tools.postprocess import grid_particles
fname='trajectories.nc'
fname_out='gridded_particle_density.nc'
grid_particles(fname,fname_out,grid_type='density',extents=None,dx_m=None,max_only=False)
```

In this case, the extent of the grid and the grid resolution are computed dynamically inside the function. You can however define these yourself by providing `extents` and `dx_m` variables. By default, the function computes the gridded output at every time-step in the output file, but you can use `max_only=True` if you only want to maximum field over the entire run. The minimum time to particles arriving (from the start of the release) is also provided as an output variable. In the case of an oil spill simulation, you can change the `grid_type` input to `surface_oil` `stranded_oil`.

As per running the model, you can do also call this function from the command line interface (`cli.py`):

```sh
python <path-to-somisana-opendrift>/cli.py
              grid_particles \
                --config_dir <your-config-dir> \
                --fname trajectories.nc \                                                                                                                
                --fname_gridded gridded_particle_density.nc \
                --grid_type density
```

Have a look at the `cli.py` function for the input options. Alternatively, you can run the `cli.py` functions inside a docker container. Notice the inputs to the `cli.py` function are identical to the input to the docker image, since the `cli.py` is the entry point (i.e. it automatically gets run) when you run the image:

```sh
docker run --rm --user root -v <your-config-dir>:/mnt/tmp/config_dir ghcr.io/saeon/somisana-opendrift_main:latest \
              grid_particles \
                --config_dir /mnt/tmp/config_dir \
                --fname trajectories.nc \                                                                                                                
                --fname_gridded gridded_particle_density.nc \
                --grid_type density
```

## Plot/animate the gridded output

