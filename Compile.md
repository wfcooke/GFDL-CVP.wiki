`set platform={intel|gnu|pgi}`

`set target={debug|repro-openmp|prod-openmp}`

`mkdir -p build/LOAR2.$platform.symmetric.$target/`

`cd build/LOAR2.$platform.symmetric.$target/; `

#### Preprocess the land model 

<pre>
mkdir land_lad2

set GIT_VERS_STR=`../../src/mkmf/bin/git-version-string ../../src/land_lad2/land_model.F90`

../../src/mkmf/bin/list_paths -o land_lad2/pathnames_land_lad2 ../../src/land_lad2 `

sed -e 's/<TAB>/\t/' > land_lad2/Makefile-cpp << EOF
CPPDEFS = -DINTERNAL_FILE_NML -g -Dintel14_bug -D_FILE_VERSION="$GIT_VERS_STR"
FRETARGET = $target

ifneq (\$(findstring hdf5,\${FRETARGET}),)

else

  CPPDEFS += -Duse_LARGEFILE

endif

vpath %.F90 \$(shell find ../../src/land_lad2 -type d)

land_lad2/%.f90: %.F90
<TAB>cpp \${CPPDEFS} -C -v -I ../../src/shared/include -o \$@ \$<

EOF

foreach foo ( `find ../../src/land_lad2 -type f -name \*.F90` )

  make -f land_lad2/Makefile-cpp land_lad2/$foo:t:r.f90

end
</pre>


`rm -f path_names ; ../../src/mkmf/bin/list_paths land_lad2/* ../../src/MOM6/{config_src/dynamic_symmetric,config_src/coupled_driver,src/*,src/*/*}/ ../../src/{shared/*,SIS2/*,ice_param/*,icebergs/*,coupler/*} ../../src/{atmos_drivers/coupled/*,atmos_param_am3/*,atmos_shared/*,atmos_cubed_sphere/{model/*,model_nh_null/*,tools/*,driver/coupled/*}} ;
../../src/mkmf/bin/mkmf -t ../../src/mkmf/templates/ncrc-$platform.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD -DLAND_BND_TRACERS -Duse_AM3_physics" path_names `

Pick one of the following

`(cd build/LOAR2.$platform.symmetric.debug/;  source ../env/$platform ; make NETCDF=4 DEBUG=1 -j)`

`(cd build/LOAR2.$platform.symmetric.repro-openmp/;  source ../env/$platform ; make NETCDF=4 REPRO=1 OPENMP=1 -j)`

`(cd build/LOAR2.$platform.symmetric.repro-openmp/;  source ../env/$platform ; make NETCDF=4 PROD=1 OPENMP=1 -j)`
