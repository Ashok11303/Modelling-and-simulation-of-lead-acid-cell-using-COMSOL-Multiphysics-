# Modelling-and-simulation-of-lead-acid-cell-using-COMSOL-Multiphysics
Developed and analysed a full-cell lead-acid battery simulation model using COMSOL Multiphysics to study electrochemical behaviour and battery performance under different operating conditions. 

Geometry: COMSOL built-in lead-acid cell. Model setup, parameters (from literature), studies, and post-processing: my own work.
Tools: COMSOL Multiphysics (with the Battery Design Module, if that is what you used).
Model setup: physics interfaces, study type (time-dependent), C-rates simulated (list them: C/20, C/10, 1C, etc.), temperature if relevant.
Equations and parameters table: the conductivity and diffusivity correlations are taken from the literature 
<img width="960" height="130" alt="image" src="https://github.com/user-attachments/assets/25d43592-c8e9-439e-9da3-2f48efe1f0c2" />


## Observations
Higher C-rates give a lower starting voltage and a faster voltage dropl, because ohmic, activation and concentration losses grow with current.
At 1C, about 50% of the SOC is used in 1800 s (0.5 h), consistent with the cell's nominal capacity of 6.2 Ah.
At C/10 and C/20 the voltage stays above 2.09 V and the SOC changes by only a few percent.


## Results 
### Figure 1: State of charge at different C-rates 
<img width="827" height="640" alt="image" src="https://github.com/user-attachments/assets/6f46425d-4aa5-49d2-95ae-01cf199bf8d7" />

### Figure 1: voltages at different C-rates
<img width="861" height="666" alt="image" src="https://github.com/user-attachments/assets/0c3ca441-c2a9-47e1-8493-1b9ff05435af" />

