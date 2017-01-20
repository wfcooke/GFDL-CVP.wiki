# Data Assimilation Requirements 

GFDL-CVP configurations will be used to test and develop data assimilation software. The requirements are to meet or exceed the capability of the existing coupled ensemble framework in use at @NOAA-GFDL based on MOM4/SIS/AM2/LM2 code within the newer codebase with MOM6/SIS2/AM4/LM4.

In the ensemble framework, multiple members are concurrently executed on distinct processing elements (PEs).  In GFDL models using the FMS infrastructure, concurrent execution of the model components (Atmosphere, Land, Sea-Ice and Ocean) may be carried out on separate PEs, or serial execution on common PEs. The former introduces additional lagging between the components , which can lead to know coupled instabilities, but is desirable for computational throughput.     

[A single coupled ensemble member](https://drive.google.com/open?id=1yUt18ep9K1BmJCx2SrJHqYOLTSenip3Z_xkVIt0s7E8)

Figure A: A coupled configuration with a single member running concurrently in the atmospheric and ocean components. Flux exchange is done on the global PE set (OPE+APE). This involves a broadcast of information from the limited PEs to the global list, followed by computation of fluxes and then a reverse broadcast back to the component list

[Multiple coupled ensemble members](https://drive.google.com/open?id=1VyqkXrh_pEjCzy5dKgLUhiqC0QyiP9FT_5PNm2QdvGw)  

Figure B: A two member ensemble running concurrently. In this case, the surface flux exchange is calculated on the respective member PE list (model-A fluxes are calculated on OPE0-3+APE0-1 and model-B fluxes on OPE4-7+APE2-3) in the case where the members  are running independently.

Ensemble data assimilation (EDA) requires state vector information for each member be collected on a common PE set.  

[Ensembles with communication](https://drive.google.com/open?id=16506FlrBf0_zAhm2o0YczltzO5o_7wjLcRdEuosTOq4) 
  
Figure C: In this case, members 1 and 2 remain on their original PEs but these formerly distinct PE lists are combined. This allows for the construction of an ensemble state vector for each model component.

___

The coupled EDA procedure is as follows:




 