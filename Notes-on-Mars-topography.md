On Casper:

```
qcmd -l walltime=24:00:00 -A P03010039 -l select=1:ncpus=4:mem=200GB -- ./cube_to_target --compute_sgh30_from_sgh_fac 0.50000000000000000 --jmax_segments 5000000 --smoothing_over_ocean --grid_descriptor_file /glade/campaign/cesm/cesmdata/inputdata/share/meshes/ne16np4_ESMFmesh_cdf5_c20211018.nc --intermediate_cs_name /glade/campaign/cgd/amp/pel/topo/cubedata/mars-ncube3000.nc --output_grid ne16np4 --smoothing_scale 200.0 --name_email_of_creator Lauritzen  >& mars.output &
```

Different levels of smoothing:

## Default Earth level of smoothing (--smoothing_scale 200.0):

<img width="1765" height="1139" alt="Screenshot 2026-01-30 at 9 17 40 AM" src="https://github.com/user-attachments/assets/64e1ad0e-f0ab-4a13-9baf-bc983b6d261f" />

## --smoothing_scale 300.0

<img width="1763" height="1134" alt="Screenshot 2026-01-30 at 9 18 35 AM" src="https://github.com/user-attachments/assets/66221dd8-6bb1-4407-82e4-3a2650100bab" />


# bin_to_cube

When running on Derecho the model stopped with error message "Killed". It looks like it ran out of memory. Problem fixed by logging into casper and run on a node with:

```
execcasper -A P03010039 -l select=1:ncpus=4:mem=100GB
```

