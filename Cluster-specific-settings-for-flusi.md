Let us collect cluster specific tips and tricks here to make live easier for eveybody

# Ada
Ada is the hybrid cluster at IDRIS.
Note on ada you do not directly have a `.bashrc` file   
The comilers and the MPI environment are automatically loaded with the module `compilerwrappers/yes(default)`. Before doing anything, set 

        export mpif90=ifort
        export FC=mpiifort

to use the ifort compiler. You should add this to the .bashrc.
    

* **FFTW**: no special remarks, works as specified in the [install guide](https://github.com/pseudospectators/FLUSI/wiki/Installation-Guide)

        export FFT_ROOT="${HOME}/src/fftw-3.3.3"

* **P3DFFT**: content of makeinc (in $P3DFFT_ROOT/build):

        DFLAGS = -DFFTW -DESTIMATE -DSTRIDE1
        CC = mpicc
        FF = mpiifort
        FFLAGS = -O3 
        AR = ar
        ARFLAGS = -v -r -u
        LDFLAGS= -O3 -L${FFT_ROOT}/lib -lfftw3 -lm 
        INCL = -I${FFT_ROOT}/include

  don't forget the include path:

        export P3DFFT_ROOT="${HOME}/src/p3dfft"

* **HDF5**: is preinstalled, so 

        module load hdf5/mpi/1.8.9   

 then set the path   

        export HDF_ROOT=/smplocal/pub/HDF5/1.8.9/par/  

* **FLUSI**: set compiler flags:

        export FFLAGS="-O3"

* **SUMMARY**: After installation, in my .bash_profile, the following is appended (for simpler copy/paste):
       
        export mpif90=ifort
        export FC=mpiifort
        export FFT_ROOT="${HOME}/src/fftw-3.3.3"
        export P3DFFT_ROOT="${HOME}/src/p3dfft"
        module load hdf5/mpi/1.8.9   
        export HDF_ROOT=/smplocal/pub/HDF5/1.8.9/par/  
        export FFLAGS="-O3"


# Mesocentre
Mesocentre is located in Marseille (nord)
Before doing anything, load ifort compiler + MPI environment:

   module load intel/12.1 mpich2/intel/1.4.1

* **FFTW**: no special remarks, works as specified in the [install guide](https://github.com/pseudospectators/FLUSI/wiki/Installation-Guide)

        export FFT_ROOT="${HOME}/src/fftw-3.3.3"

* **P3DFFT**: content of makeinc (in $P3DFFT_ROOT/build):

        DFLAGS = -DFFTW -DESTIMATE -DSTRIDE1
        CC = mpicc
        FF = mpif90 -c -I${FFT_ROOT}/include
        FFLAGS = -O3 
        AR = ar
        ARFLAGS = -v -r -u
        LDFLAGS= -O3 -L${FFT_ROOT}/lib -lfftw3 -lm 
        INCL = -I${FFT_ROOT}/include

  then just type `make`
  don't forget the include path:

        export P3DFFT_ROOT="${HOME}/src/p3dfft"

* **HDF5**: is preinstalled, just type 
        
        export HDF_ROOT="/LOGINSTO/softs/hdf5/intel/1.8.8/"  

* **FLUSI**: set compiler flags:

        export FFLAGS="-O3"

* **SUMMARY**: After installation, in my .bash_profile, the following is appended (for simpler copy/paste):
       
        export mpif90=ifort
        export FC=mpiifort
        export FFT_ROOT="${HOME}/src/fftw-3.3.3"
        export P3DFFT_ROOT="${HOME}/src/p3dfft"
        module load hdf5/mpi/1.8.9   
        export HDF_ROOT=/smplocal/pub/HDF5/1.8.9/par/  
        export FFLAGS="-O3"





# Duke
Is M2P2's home cluster

# Sugiton
This is a machine with Fedora 18 and the gfortran compiler