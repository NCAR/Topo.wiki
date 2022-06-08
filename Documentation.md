# How to generate "standard" topography files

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