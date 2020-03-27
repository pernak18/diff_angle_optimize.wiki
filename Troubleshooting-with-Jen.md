# By-Band Optimization

* start with https://github.com/pernak18/diff_angle_optimize#by-band-optimization- (can skip over everything before that section)
* CHANGE THE DEFAULT RANK TO LINEAR
* point reference netCDF files to test suite (need a link for this):
```
% ls -l rrtmgp-lw-inputs-outputs-clear-ang-3.nc
lrwxrwxrwx. 1 rpernak blue 96 Jan 16  2019 rrtmgp-lw-inputs-outputs-clear-ang-3.nc -> /rd47/scratch/RRTMGP/RRTMGP_SVN/trunk/test/lw_solver/ref/rrtmgp-lw-inputs-outputs-clear-ang-3.nc
% ls -l rrtmgp-lw-inputs-outputs-clear.nc
lrwxrwxrwx. 1 rpernak blue 90 Jan 16  2019 rrtmgp-lw-inputs-outputs-clear.nc -> /rd47/scratch/RRTMGP/RRTMGP_SVN/trunk/test/lw_solver/ref/rrtmgp-lw-inputs-outputs-clear.nc
```
* path to `lw_solver_opt_angs` (maybe just as simple as a `-e ./lw_solver_opt_angs` needed, but absolute path is better)
* copy `/nas/project/p2097/rpernak/diff_angle_optimize/rrtmgp-lw-inputs-outputs-default.nc` to working directory
* in `angle_optimize.py`, you see at the bottom (in `main()`) that i instantiate an object called `newRefObj` with a bunch of parameters in a dictionary; i need you to change the path value for the `notebook_path` key to something that exists on your machine. the directory is the important part -- the file should be created by the code

# Modifying the Optimization

* make the directories
* move the `.npz` files (16 for up and down) to the directories
* in the constructor (`__init__()`) of the `combineBandmerge` class, un-hard-code strings to the references and executable.
* ew, nomenclature is pretty bad: `e2e_modify_optimization.py` is really end-to-end _plotting_, `make_config_files.py` does more than just plotting and is the real end-to-end script.