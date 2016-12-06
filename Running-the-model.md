#### Running the model

#### Get an interactive session

<pre>
msub -m n -I -X -q urgent -l walltime=1:00:00,size=8

set platform={intel|gnu|pgi}

set target={debug|repro-openmp|prod-openmp}

cd GFDL-CVP/LOAR2_config
mkdir RESTART
source ../build/env/$platform
aprun -n 216 ../build/LOAR2.$platform.symmetric.$target/MOM6 

</pre>

This should run a 1 day job on 216 cores with one OpenMP thread.