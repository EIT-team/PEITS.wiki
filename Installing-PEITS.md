#1.1 Downloading and installing the required modules (LINUX/UNIX only)

Create a new folder — e.g. Peits (Parallel EIT Solver) where the modules will
be installed. First, the external libraries should be installed. PETSc can be downloaded with
Git:

`git clone -b maint https://bitbucket.org/petsc/petsc petsc`

This will create a _petsc_ subfolder. The PETSc libary needs to be configured with the following commands:

`cd petsc`

    ./configure --prefix=/home/username/PEITS/petscBUILD --with-x=0 --with-debugging=0 -CFLAGS="-O3 -DNDEBUG -ffast-math" --with-parmetis=1 --download-parmetis=yes --with-hypre=1 --download-hypre=yes --with-superlu_dist=1 --download-superlu_dist=yes --with-mumps=1 --download-mumps=yes --with-ml=1 --download-ml=yes --with-metis=1 --download-metis=yes --download-scalapack=yes --download-blacs=yes

**Important** Change the _--prefix=/home/username/PEITS/petscBUILD_ portion of the configure command to reflect the actual location of the PEITS installation. e.g. _--prefix=/home/tom/PEITS/petscBUILD_