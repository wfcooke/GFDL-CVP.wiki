#### Running the model

`set platform={intel|gnu|pgi}`

`set target={debug|repro-openmp|prod-openmp}`


<pre>
cd GFDL-CVP/LOAR2_config
mkdir RESTART
source ../build/env/$platform
aprun -n 216 ../build/LOAR2.$platform.symmetric.$target/MOM6 

</pre>

This should run a 1 day job on 216 cores with one OpenMP thread.