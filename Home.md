# Welcome to the AMM75 wiki!

## **Initial notes**

**(1) Create the coordinates.nc file**

A python notebook, coarsen_amm15_coordinates.ipynb, is in the repository which does the following

1. Get the AMM15 coordinates.nc file. On archer2 this is /work/n01/n01/shared/CO_AMM15/P1_INPUTS/COORDINATES/amm15.coordinates.nc
2. To get the AMM75 coordiantes we take every 5th lat/lon of AMM15
3. To get the horizontal scale factors e[1,2][t,u,v,f], which define the horizontal surface areas of the cells, we compute them manually using the definitions in the NEMO manual.
4. Save to disk

**(2) Create bathy_meter.nc file**

A python notebook, Coarsen_bathy.ipynb, is in the repository which does the following

1. Get the bathymetry used in AMM15. On Jasmin this is 






