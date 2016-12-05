

`mkdir -p build/MOM6_SIS2.$platform.symmetric.debug/`
`(cd build/MOM6_SIS2.$platform.symmetric.debug/; \`
`rm -f path_names; ../../bin/list_paths ../../src/MOM6/{config_src/dynamic_symmetric,config_src/coupled_driver,src/*,src/*/*}/ ../../src/FMS/ ../../src/ice_ocean_extras/{monin_obukhov,ice_param,di\`
`ag_integral}/* ../../src/{SIS2/*,land_null/*,icebergs/*,atmos_null/*,coupler/*} ; \`
`../../bin/mkmf -t ../../src/mkmf/templates/ncrc-$platform.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD -DLAND_BND_TRACERS -Duse_AM3_physics" path_names; \`
`ln -sf ../shared.$platform.repro/*.{o,mod} .)`
`(cd build/MOM6_SIS2.$platform.symmetric.debug/; source ../../build/env/$platform; make NETCDF=4 DEBUG=1 -j)`
