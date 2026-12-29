#### Experimental EMB Application

An extension of the LPLSP methodology for experimentally measured electromechanical brake (EMB) electronic control unit (ECU) systems.

The implementation jointly estimates effective MOSFET power-loss coefficients and thermal-network parameters using measured phase currents, PWM duty cycles, and temperature histories.

The study-specific implementation includes:

- Parameter-estimation and temperature-prediction scripts
- Solver configuration and regularization settings
- Training and validation dataset assignments
- Fitted electrical-loss and thermal-network parameters
- A representative example demonstrating the workflow

Location: `code/experimental_EMB/`

# References

1. Padmanabhan, N. and Neely, J., 2026. A Data-Efficient Physics-Informed Reduced Order Thermal Model for an Electronic Control Unit of an Electromechanical Brake System. arXiv preprint arXiv:2612.15553. 