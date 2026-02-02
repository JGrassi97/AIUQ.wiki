AIFS-ens version 1.0 is the first public released probabilistic weather forecasting system developed by ECMWF.

If you are looking for the official documentation:
 - The model is distributed from Hugging Face at the following [link](https://huggingface.co/ecmwf/aifs-ens-1.0).
 - The ECMWF confluence wiki page can be found [here](https://confluence.ecmwf.int/display/FCST/Implementation+of+AIFS+ENS+v1)
 - The paper "AIFS-CRPS: ensemble forecasting using a model trained with a loss function based on the continuous ranked probability score" [here](https://www.nature.com/articles/s44387-026-00073-7)


## Native output
### Variables

Pressure level variables: 

| Long name | Model code | 
| :--- | :---: | 
| Specific humidity | q |
| Temperature | t |
| U component of wind | u | 
| V component of wind| v |
| Vertical velocity | w |
| Geopotential | z | 

- Data are produced on the following levels: 1000, 925, 850, 700, 600, 500, 400, 300, 250, 200, 150, 100, 50  [hPa]

Single level variables: 
| Long name | Model code | 
| :--- | :---: | 
| U component of wind at 10 meters | 10u| 
| V component of wind at 10 meters | 10v | 
| U component of wind at 100 meters | 100u| 
| V component of wind at 100 meters | 100v | 
| Dew point temperature at 2 meters | 2d | 
| Air temperature at 2 meters | 2t | 
| Mean sea level pressure | msl | 
| Skin temperature | skt | 
| Surface pressure | sp |
| Total column water | tcw |
| Convective precipitation | cp |
| Runoff | ro |
| Total precipitation | tp |
| Soil temperature | stl* |
| Surface short-wave (solar) radiation downwards | ssrd |
| Surface long-wave (thermal) radiation downwards | strd |
| Snowfall | sf |
| Total cloud cover | tcc |
| Medium cloud cover | mcc |
| High cloud cover | hcc |
| Low cloud cover | lcc |

### Resolution
AIFS-ens v1.0 infers data on the [N320 gaussian grid](https://www.ecmwf.int/en/forecasts/documentation-and-support/gaussian_n320), which approximately corresponds to 0.25°. 
For semplicity, in AIUQ the output data are interpolated on a regular grid (0.25 / 1 / 1.5 / 2) according to the value provided in the main.yml file. The regridding is performed using ECMWF earthkit-regrid [package](https://earthkit-regrid.readthedocs.io/en/latest/).


