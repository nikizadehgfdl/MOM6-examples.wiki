These are notes on how to build/run on anl theta
```
cd MOM6-examples
mkdir -p build/theta.intel17-xCORE-AVX-I/shared/prod-openmp

#cp ~trobinso/warsaw/build_avx512_intel17/env.cshrc  build/theta.intel17-xCORE-AVX-I/env
cat build/theta.intel17-xCORE-AVX-I/env
 module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray
 module unload cray-netcdf cray-hdf5
 module load PrgEnv-intel/6.0.4
 module swap intel intel/17.0.4.196
 module load cray-hdf5/1.10.0
 module load cray-netcdf/4.4.1.1.3

 setenv KMP_STACKSIZE 512m
 setenv NC_BLKSZ 1M
 setenv F_UFMTENDIAN big
 setenv KMP_STACKSIZE 512m
 setenv NC_BLKSZ 1M
 setenv OMP_SCHEDULE "static,1"

source build/theta.intel17-xCORE-AVX-I/env

cp ~trobinso/warsaw/build_avx512_intel17/intel.mk.avx src/mkmf/templates/theta-intel_avx.mk

(cd build/theta.intel17-xCORE-AVX-I/shared/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 PROD=1 OPENMP=1 libfms.a)

(cd build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/prod-openmp' -p MOM6 -l '-L../../shared/prod-openmp -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 PROD=1 OPENMP=1 MOM6)




```