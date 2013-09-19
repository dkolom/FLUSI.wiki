# Cluster specific settings for flusi
Let us collect cluster specific tips and tricks here to make live easier for eveybody

## Ada
Ada is the hybrid cluster at IDRIS.
Note on ada you do not directly have a `.bashrc` file   
The comilers and the MPI environment are automatically loaded with the module `compilerwrappers/yes(default)`   

* **FFTW**: no special remarks, works as specified in the [install guide](https://github.com/pseudospectators/FLUSI/wiki/Installation-Guide)
* **P3DFFT**: no special remarks, works as specified in the [install guide](https://github.com/pseudospectators/FLUSI/wiki/Installation-Guide). not this is very fast.
* **HDF5**: is preinstalled, so 

        module load hdf5/mpi/1.8.9   

 then set the path   

        export HDF_ROOT=/smplocal/pub/HDF5/1.8.9/par/  

* **FLUSI**: set compiler flags:

        export FFLAGS="-O3"

## Mesocentre
Mesocentre is located in Marseille (nord)

## Duke
Is M2P2's home cluster

## Sugiton
This is a machine with Fedora 18 and the gfortran compiler