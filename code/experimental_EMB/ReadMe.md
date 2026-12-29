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
### Training Data: Only sample data is included. The experimental datasets are	not publicly available due to proprietary restrictions.
#### Thermocouple 
- Training_Thermocouple

#### Thermistor
- Training_Thermistor

### Test Data:
#### Thermocouple 
- Test_Thermocouple

#### Thermistor
- Test_Thermistor

### Output File: prediction.xlsx

### Parameters
- model_params.json
- biases.json
- R_est.npy
- K_est.npy

## References

1. Padmanabhan, N. and Neely, J., 2026. A Data-Efficient Physics-Informed Reduced Order Thermal Model for an Electronic Control Unit of an Electromechanical Brake System. arXiv preprint arXiv:2612.15553. 
