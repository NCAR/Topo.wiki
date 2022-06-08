# How to setup topo software and test it

1. The instructions below assume you have cloned this repository and are in the repository directory. For example:
```
% git clone https://github.com/NCAR/Topo
% cd Topo
```
2. To run latest science validated tag:
```
% git checkout NCAR_Topo_2_0
```
3. Code to generate topography data is in:
```
% cd cube_to_target
```
4. Compile code (on NCAR's Cheyenne cluster). Any specific compiler options can be changed in machine_settings.make)
```
% module load gnu/9.1.0 
% make
```
5. To test that code works properly you may run one of the fast regression tests:
```
% source regr_test1.sh
```
6. If the regression test passed you should see
```
SUMMARY of cprnc:
 A total number of     22 fields were compared
          of which      0 had non-zero differences
               and      0 had differences in fill patterns
               and      0 had different dimension sizes
 A total number of      0 fields could not be analyzed
 A total number of      3 fields on file 1 were not found on file 2.
 A total number of      0 fields on file 2 were not found on file 1.
  diff_test: the two files DIFFER only in their field lists
```

# Namelist 

The topo software operates in terms of command line namelist variables, e.g.,
```
./cube_to_target --grid_descriptor_file ../regression-test-data/ne30pg3.nc  --intermediate_cs_name /glade/p/cgd/amp/pel/topo/cubedata/gmted2010_modis_bedmachine-ncube3000-220518.nc --output_grid ne30pg3 --smoothing_scale 100.0 --name_email_of_creator 'Peter Hjort Lauritzen, pel@ucar.edu'
```

## Required namelist variables

Namelist | Description
-- | --
grid_descriptor_file |  specify either SCRIP or ESMF format grid-descriptor file
intermediate_cs_name | specify intermediate cubed-sphere file (default on Cheyenne shown above)
output_grid          | grid identifier (recommend to follow standard CIME naming convention)
smoothing_scale      | specify amount of smoothing; standard smoothing level used in CAM is 100.0km for 1 degree applications, 50.0km for 1/2 degree, and so on. For rougher topography reduce smoothing scale.
name_email_of_creator| your name and Email address (for meta data on final netCDF file)

Namelist | Description
-- | --
find_ridges          | compute sub-grid scale variables related to orientation of ridges
output_data_directory | Directory where final topography file is placed (WARNING: software does not check is directory exists!). Default is output/

## Namelist variables for regional refinement grids


## Namelist variables for Laplacian smoother

## Miscellaneous namelist options
