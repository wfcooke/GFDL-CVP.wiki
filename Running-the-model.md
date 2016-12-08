#### Running the model

#### Get an interactive session

<pre>
msub -m n -I -X -q urgent -l walltime=1:00:00,size=7

set platform={intel|gnu|pgi}

set target={debug|repro-openmp|prod-openmp}

cd GFDL-CVP/LOAR2_config
mkdir RESTART
source ../build/env/$platform
aprun -n 216 ../build/LOAR2.$platform.symmetric.$target/MOM6 

</pre>

This should run a 1 day job on 216 cores with one OpenMP thread.

#### Changing runtime parameters

There are various parameters you might want to change for testing. These can be tested by editing input.nml

1. Run length
 In `coupler_nml` change `months`, `days` and `hours` to the values you wish to run out to.
 There may be a lower limit on the number of hours you may have to run.

2. Core count
 In `coupler_nml` change `atmos_npes` and `ocean_npes` to appropriate values.
 
3. OpenMP
 If you want to test OpenMP, edit input.nml and change `atmos_nthreads` in `coupler_nml` to various numbers of threads. 
Currently MOM6 is not compiled with OpenMP.

The run command will need to be changed to e.g.

`aprun -n 48 -d 2 ../build/LOAR2.$platform.symmetric.$target/MOM6 : -n 120 -d 1 ../build/LOAR2.$platform.symmetric.$target/MOM6 `

This is an example of running 48 MPI processes with 2 threads on the atmosphere/land/ice components and 120 MPI processes on the ocean components.

