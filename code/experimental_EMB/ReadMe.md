# Experimental EMB Application

An extension of the LPLSP methodology for experimentally measured electromechanical brake (EMB) electronic control unit (ECU) systems.

The implementation jointly estimates effective MOSFET power-loss coefficients and thermal-network parameters using measured phase currents, PWM duty cycles, and temperature histories.

The study-specific implementation includes:

- Parameter-estimation and temperature-prediction scripts
- Solver configuration and regularization settings
- Training and validation dataset assignments
- Fitted electrical-loss and thermal-network parameters
- A representative example demonstrating the workflow

## Files 
### ROM Code: `code/experimental_EMB/EMB_ROM.ipynb`
### Training Data:
#### Thermocouple 
- Training_40kN_1_Thermocouple
- Training_40kN_2_Thermocouple
- Training_70kN_1_Thermocouple

#### Thermistor
- Training_45kN_Thermistor
- Training_70kN_Thermistor

### Test Data:
#### Thermocouple 
- Test_40kN

#### Thermistor
- Test_2_50kN

### Output File: prediction.xlsx

### Parameters
- model_params.json
- biases.json
- R_est.npy
- K_est.npy

## References

1. Padmanabhan, N. and Neely, J., 2026. A Data-Efficient Physics-Informed Reduced Order Thermal Model for an Electronic Control Unit of an Electromechanical Brake System. arXiv preprint arXiv:2612.15553. 
