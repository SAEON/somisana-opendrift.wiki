This is a tutorial on how to set up a simple OpenDrift simulation using ocean and atmospheric forcing files which are produced as part of SOMISANA's [operational workflow](https://github.com/SAEON/somisana-croco). Some of the content of this page is taken from [this wiki entry](https://github.com/SAEON/somisana-opendrift/wiki/3.-Run-a-local-simulation), but here we don't try and run any of the SOMISANA's pre-setup OpenDrift configurations.

## 1. Prerequisites

You need to have the `opendrift` mamba (or conda) environment setup as per the [installation instructions](https://github.com/SAEON/somisana-opendrift/wiki/1.-Installation). 

To try and simplify things for the purposes of this tutorial, some sample ocean and atmospheric forcing files can be downloaded from [here](https://drive.google.com/file/d/1kpv40OwVvNTlrCPxSvQEGaKGN4rGmaIP/view?usp=sharing).

As a first step, download the forcing files, create a new local directory for carrying out this tutorial, and copy in the forcing files. Assuming you are working in a Linux environment:

```sh
mkdir /home/$USER/OpenDrift_tutorial
cd /home/$USER/OpenDrift_tutorial
mkdir forcing
mv path/to/downloaded/files/* forcing
```

In the `forcing` directory you should have these files (as the file names suggest, all files were created from an operational run initialised at 2024-10-14 00:00:00):

```sh
GFS_u_20241014_00.nc # the u component of GFS winds, subset to cover the SA EEZ. The file format is as required by CROCO using ONLINE interpolation
GFS_v_20241014_00.nc # the v component of GFS winds, subset to cover the SA EEZ. The file format is as required by CROCO using ONLINE interpolation
MERCATOR_20241014_00.nc # the global ocean model forecast output run by Mercator, subset to cover the SA EEZ
croco_sa_west_20241014_00_6hrly.nc # a SOMISANA CROCO output file for the sa-west domain, subset in time to reduce file size
```

## 2. Using Mercator currents only

Now we're ready to set up a simple OpenDrift simulation. We'll start by setting up a run which only uses the `MERCATOR_20241014_00.nc` ocean currents. This is a global Ocean General Circulation Model (OGCM), with data on a regular lon/lat grid. Let's create a new directory for this purpose:

```sh
mkdir 01_mercator
cd 01_mercator
```

The [OpenDrift](https://opendrift.github.io/) documentation is very good (e.g. see their [tutorial](https://opendrift.github.io/tutorial.html#)). You'll see that a simple surface drift experiment running on a local file with a regular grid can, for example, be set up as per the python code below. In this example, we are running the `OceanDrift` module, which simulates the transport due to ocean physics and winds, but does not include any additional processes. Copy this into a file called `run_od.py`:

```python
from datetime import datetime, timedelta
from opendrift.models.oceandrift import OceanDrift
from opendrift.readers import reader_netCDF_CF_generic

o = OceanDrift(loglevel=0)

# read in some forcing
reader_ogcm = reader_netCDF_CF_generic.Reader('../forcing/MERCATOR_20241014_00.nc')
o.add_reader(reader_ogcm)

# configure some physical processes
o.set_config('general:coastline_action', 'stranding') 
o.disable_vertical_motion()

# seed some particles
o.seed_elements(lon=18, lat=-34, # wherever you want to release your particles
                time=datetime(2024,10,14,0,0,0), # when you want to release them 
                number=5000, # how many you want to release
                radius=3000) # the standard dev. (m) around the release point

# run the model
o.run(duration=timedelta(days=5), 
      time_step=timedelta(minutes=15), 
      time_step_output=timedelta(minutes=60), 
      outfile='trajectories.nc') 

# do a plot
o.plot(filename='plot.jpg')
```

Then to run the code:

```sh
conda activate opendrift
python run_od.py
```

If successful, you should see a `trajectories.nc` file i.e. the output from the model and a `plot.jpg` file which depicts where the particles ended up at the end of the run.

## 3. Using GFS winds only

Now let's see how the particle trajectories change if we set up a simulation which only uses the GFS winds as forcing. In a similar way, we can set up a new directory:

```sh
cd ..
mkdir 02_gfs
cd 02_gfs
```

Then copy this code into a file called `run_od.py`:

```python
from datetime import datetime, timedelta
from opendrift.models.oceandrift import OceanDrift
from opendrift.readers import reader_netCDF_CF_generic
import xarray as xr

o = OceanDrift(loglevel=0)

# read in the ogcm forcing
# reader_ogcm = reader_netCDF_CF_generic.Reader('../forcing/MERCATOR_20241014_00.nc')
# o.add_reader(reader_ogcm)
#
# read in the wind forcing
# we're opening the file as an xarray dataset before passing to reader_netCDF_CF_generic
# because of issues with the time conversion inside the reader
# the file format is designed to be used as an input to CROCO with ONLINE interpolation
reader_gfs_u = reader_netCDF_CF_generic.Reader(xr.open_dataset('../forcing/GFS_u_20241014_00.nc'))
o.add_reader(reader_gfs_u)
reader_gfs_v = reader_netCDF_CF_generic.Reader(xr.open_dataset('../forcing/GFS_v_20241014_00.nc'))
o.add_reader(reader_gfs_v)

# configure some physical processes
o.set_config('general:coastline_action', 'stranding') 
o.disable_vertical_motion()

# seed some particles
o.seed_elements(lon=18, lat=-34, # wherever you want to release your particles
                time=datetime(2024,10,14,0,0,0), # when you want to release them 
                number=5000, # how many you want to release
                radius=3000, # the standard dev. (m) around the release point
                wind_drift_factor=0.03 # the fraction of the 10 m wind speed used in advection
                )

# run the model
o.run(duration=timedelta(days=5), 
      time_step=timedelta(minutes=15), 
      time_step_output=timedelta(minutes=60), 
      outfile='trajectories.nc') 

# do a plot
o.plot(filename='plot.jpg')
```

Then to run the code in the same way as before to see the particle advection due to winds.

## 4. Using Mercator currents and GFS winds

The see the combined effect of OGCM currents and GFS winds, we can create a new directory as before:

```sh
cd ..
mkdir 03_mercator_gfs
cd 03_mercator_gfs
```

Then copy the same block of code for running with GFS above, and just uncomment the lines related to reading in the Mercator currents. Re-run the model and have a look at the output.

## 5. Using the somisana-opendrift config.py file (Mercator currents and GFS winds)

Our somisana-opendrift repo is really a just wrapper around the official OpenDrift code, with some pre-configured setups and some bespoke postprocessing. At the time of writing, we have three pre-configured setups, which are defined by the three `config_*.py` files located in the `somisana-opendrift/configs` directory. You'll see configuration files for running `oceandrift`, `oil` or `leeway` modules. These refer to modules which you can read up on in the OpenDrift documentation. You'd want to use `oceandrift` for generic ocean + wind drift, while `oil` and `leeway` have specific applications in mind. Each `config_*.py` file contains a namelist of input variables which are parsed to the relevant OpenDrift module, via the relevant function in `somisana-opendrift/opendrift_tools/run.py`. Have a look at the `run.py` file to see how each OpenDrift module gets set up and run.

These `config*.py` files are used as part of our operational workflow to initialise OpenDrift simulations based on our operational CROCO output (run from [here](https://github.com/SAEON/somisana-croco)) as well as all larger scale regional forcing files, but they can be easily modified to run local simulations, as explained below. This is particularly useful for development of the operational code, or for running your own simulations with your own input forcing files. The input namelists provided in the `config_*.py` files are hardly exhaustive, but provide at least some flexibility. Should you want to incorporate more configurable options, you can add them to the `config_*.py` files, and then edit the `run.py` file accordingly to parse the inputs.

Let's use the `config_oceandrift.py` template file to run our own simulation forced by Mercator currents and GFS winds as above. 
To run an OpenDrift simulation from our repo, you can use one of the `config_*.py` files located in the `somisana-opendrift/configs` directory. For example, to run an oil spill simulation:

```sh
cd .. # i.e. /home/$USER/OpenDrift_tutorial
mkdir 04_mercator_gfs
cd 04_mercator_gfs
cp <path-to-somisana-opendrift-repo>/configs/config_oceandrift.py config.py # note the file gets renamed to the generic config.py
```

Then edit the `config.py` file accordingly - particularly things like the paths to the forcing files which will obviously not be relevant for your local run. For this run, just comment out the `croco_files` variable in the `config.py` file, so we can check this solution with what we got with the previous `03_mercator_gfs` run. You'll also want to edit variables like lon_release, lat_release, radius, release_dur, and release_start_time. If you're interested to see how the forcing files are added to your OpenDrift configuration, you can check out `somisana-opendrift/opendrift_tools/preprocess.py`, which is called from the relevant function in `run.py`.

To run the model, you can copy the following python code into a `run_od.py` file:

```python
from opendrift_tools.run import oceandrift as run_oceandrift # or import oil as run_oil or import leeway as run_leeway
run_oceandrift(<dir-with-config-file>) # or run_oil or run_leeway
```

After running the file, you'll see a `trajectories.nc` output file in the same directory as your `config.py` file. To get a quick plot similar to the runs we did above, you can copy this python code into a `plot_od.py` file:

```python
from opendrift.models.oceandrift import OceanDrift
o = OceanDrift(loglevel=50)
o.io_import_file('trajectories.nc')
o.plot(filename='plot.jpg')
```

You can compare this output with what you got with `03_mercator_gfs`. It should be almost identical (only the initial location of the particles may be slightly different)

## 6. Using the somisana-opendrift config.py file (CROCO only)

Now let's do the same simulation as above, but we'll force the model with our CROCO output file only, to see the difference the higher resolution ocean model makes.

```sh
cd .. # i.e. /home/$USER/OpenDrift_tutorial
mkdir 05_croco
cd 05_croco
cp ../04_mercator_gfs/config.py .
```

Then edit this `config.py` file so that we include only the `croco_sa_west_20241014_00_6hrly.nc` forcing file i.e. comment out the `ogcm_file` and `wind_files` variables, so we're only using the croco currents.

Then run the model and do the plot as above. Compare the output with `01_mercator` to see the effect of the higher resolution CROCO output vs the Mercator currents.

## 7. Using the somisana-opendrift config.py file (CROCO + Mercator + GFS)

Now let's add in the Mercator and gfs forcing. In fact, adding the Mercator forcing in this example makes no difference, since the particles stay inside our CROCO domain and the CROCO reader(s) are always added before the OGCM reader, so the CROCO forcing always gets priority over the Mercator forcing (go ahead and check for yourself if you like). Let's set up the run in the same way as above:

```sh
cd .. # i.e. /home/$USER/OpenDrift_tutorial
mkdir 06_croco_mercator_gfs
cd 06_croco_mercator_gfs
cp ../05_croco/config.py .
```

Then edit this `config.py` file so that we uncomment all forcing files.

Then run the model and do the plot as above. Compare the output with `04_mercator_croco` to see the effect of the higher resolution CROCO output vs the Mercator currents for a simulation which includes winds.