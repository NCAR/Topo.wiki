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
6. 