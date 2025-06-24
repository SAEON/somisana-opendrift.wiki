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

## 7. Using Mercator + CROCO currents and GFS winds

Now let's add in the Mercator and gfs forcing. In fact, adding the Mercator forcing in this example makes no difference, since the particles stay inside our CROCO domain and the CROCO reader(s) are always added before the OGCM reader, so the CROCO forcing always gets priority over the Mercator forcing (go ahead and check for yourself if you like). Let's set up the run in the same way as above:

```sh
cd .. # i.e. /home/$USER/OpenDrift_tutorial
mkdir 04_croco_mercator_gfs
cd 04_croco_mercator_gfs
```
Then copy this code into a file called `run_od.py`:

```python
from datetime import datetime, timedelta
from netCDF4 import num2date
from opendrift.models.oceandrift import OceanDrift
from opendrift.readers import reader_netCDF_CF_generic, reader_ROMS_native
import xarray as xr

o = OceanDrift(loglevel=0)

reader_croco = reader_ROMS_native.Reader('../forcing/croco_sa_west_20241014_00_6hrly.nc')
# hacky solution to correct the time, as native croco files do not contain reference time
croco_ref_time = datetime(2000,1,1) # this is specific to the CROCO file we are using
ocean_time = reader_filename.Dataset.variables['time']
reader_filename.times=num2date(ocean_time[:], 'seconds since '+str(croco_ref_time))
reader_filename.start_time = reader_filename.times[0]
reader_filename.end_time = reader_filename.times[-1]

reader_croco = set_croco_time(reader_croco,croco_ref_time)
o.add_reader(reader_croco)

# read in the ogcm forcing
# (Since we added the CROCO reader first, CROCO currents will be prioritised over MERCATOR currents)
reader_ogcm = reader_netCDF_CF_generic.Reader('../forcing/MERCATOR_20241014_00.nc')
o.add_reader(reader_ogcm)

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
