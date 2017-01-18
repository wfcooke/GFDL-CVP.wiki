# Data Assimilation Requirements 

GFDL-CVP configurations will be used to test and develop data assimilation software. The initial design will follow the coupled ensemble framework in use at @NOAA-GFDL using MOM4/SIS/AM2/LM2 code.  

In the ensemble framework, multiple members are concurrently executed on distinct processing elements (PEs).  In GFDL models using the FMS infrastructure, concurrent execution of the model components (Atmosphere, Land, Sea-Ice and Ocean) may be carried out on distinct or common PEs (concurrent vs serial coupling).   

![CoupledSchematicA](https://drive.google.com/open?id=1yUt18ep9K1BmJCx2SrJHqYOLTSenip3Z_xkVIt0s7E8)