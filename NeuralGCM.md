NeuralGCM version 1 is an hybrid General Circulation Model that combines a differentiable solver for atmospheric dynamics with machine-learning components developed by Google.

If you are looking for the official documentation:
 - The model is distributed from Google Cloud Storage [link](https://storage.cloud.google.com/neuralgcm/models/v1).
 - The python package documentation [here](https://neuralgcm.readthedocs.io/en/latest/checkpoints.html)
 - The paper "Neural general circulation models for weather and climate" [here](https://www.nature.com/articles/s41586-024-07744-y)


## Native output
### Variables

Pressure level variables: 

| Long name | Model code | 
| :--- | :---: | 
| Specific humidity | specific_humidity |
| Temperature | temperature |
| U component of wind | u_component_of_wind | 
| V component of wind| v_component_of_wind |
| Geopotential | geopotential | 

- Data are produced on the following levels:   [hPa]


### Resolution



