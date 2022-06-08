# How to generate "standard" topography files

1. The instructions below assume you have cloned this repository and are in the repository directory. For example:
```
% git clone https://github.com/NCAR/Topo
% cd Topo
```
2. To run latest science validated tag:

% git checkout NCAR_Topo_2_0

3. 

% cd cube_to_target

4. Compile code (on NCAR's Cheyenne cluster). Any specific compiler options can be changed in machine_settings.make)

% module load gnu/10.1.0
% make

5. 
1. 
If you do not already have a clone, create one:

% git clone https://github.com/<GitHub userid>/CAM
% cd CAM
% git remote add ESCOMP https://github.com/ESCOMP/CAM
% git fetch --tags ESCOMP
For help setting up a new clone see [W](https://github.com/ESCOMP/CAM/wiki/git-and-GitHub#working-with-clones)