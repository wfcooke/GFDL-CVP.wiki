

`mkdir -p build/LOAR2.$platform.symmetric.debug/`

`(cd build/LOAR2.$platform.symmetric.debug/; \`

`rm -f path_names ; ../../src/mkmf/bin/list_paths ../../src/MOM6/{config_src/dynamic_symmetric,config_src/coupled_driver,src/*,src/*/*}/ ../../src/{shared/*,SIS2/*,ice_param/*,land_lad2/*,icebergs/*,coupler/*} ../../src/{atmos_drivers/coupled/*,atmos_param_am3/*,atmos_shared/*,atmos_cubed_sphere/{model/*,model_nh_null/*,tools/*,driver/coupled/*}} ;
../../src/mkmf/bin/mkmf -t ../../src/mkmf/templates/ncrc-$platform.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD -DLAND_BND_TRACERS -Duse_AM3_physics" path_names )`

`(cd build/LOAR2.$platform.symmetric.debug/;  source ../env/$platform ; make NETCDF=4 DEBUG=1 -j)`
