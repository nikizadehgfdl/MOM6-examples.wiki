These are notes on how to build/run on anl theta
```
cd MOM6-examples
#Credits to Tom Robinson for the theta-intel_avx.mk and env.cshrc
#cp ~trobinso/warsaw/build_avx512_intel17/intel.mk.avx src/mkmf/templates/theta-intel_avx.mk
#cp ~trobinso/warsaw/build_avx512_intel17/env.cshrc src/mkmf/templates/theta-intel17.envs

source src/mkmf/templates/theta-intel17.envs
mkdir -p build/theta.intel17-xCORE-AVX-I/shared/prod-openmp

(cd build/theta.intel17-xCORE-AVX-I/shared/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 PROD=1 OPENMP=1 libfms.a)

(cd build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/prod-openmp' -p MOM6 -l '-L../../shared/prod-openmp -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 PROD=1 OPENMP=1 MOM6)

```

Run interactive

```
qsub -I -A Comp_Perf_Workshop -n 1 -t 20

cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/double_gyre
mkdir RESTART

aprun -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout

cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/benchmark
mkdir RESTART

#1 thread

aprun -j1 -d 1 -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d1

#2 threads

 aprun -j1 -d 2 -n 8 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n8d2

 aprun -j1 -d 2 -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d2

#4 threads
aprun -j1 -d 4 -n 8 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n8d4
apsched: request exceeds max nodes, alloc

aprun -j1 -d 4 -n 4 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n8d4
apsched: request exceeds max nodes, alloc


```

So, what is the meaning of -d? What's a node on theta? How many cores, .... 



Most experiments need forcings data

```

cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/global_ALE/z
mkdir RESTART
 aprun -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d1


```