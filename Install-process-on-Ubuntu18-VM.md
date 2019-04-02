```
sudo apt-get update
sudo apt-get install git gcc build-essential clang make autotools-dev autoconf automake libtool cmake scons pkg-config
sudo apt-get update
sudo apt-get install git gcc build-essential clang make autotools-dev autoconf automake libtool cmake scons pkg-config
sudo apt-get install libblas-dev liblapack-dev gfortran libboost-dev mpi-default-bin mpi-default-dev libgmp-dev libopenmpi-dev
mkdir PEITS_root
cd PEITS_root
git clone -b maint https://bitbucket.org/petsc/petsc petsc
cd petsc
git checkout 8695de0
./configure --prefix=/home/vagrant/PEITS_root/petscBUILD --with-x=0 --with-debugging=0 -CFLAGS="-O3 -DNDEBUG -ffast-math" --with-parmetis=1 --download-parmetis=yes --with-hypre=1 --download-hypre=yes --with-superlu_dist=1 --download-superlu_dist=yes --with-mumps=1 --download-mumps=yes --with-ml=1 --download-ml=yes --with-metis=1 --download-metis=yes --download-scalapack=yes --download-blacs=yes --with-cxx-dialect=C++11
make all test
```
