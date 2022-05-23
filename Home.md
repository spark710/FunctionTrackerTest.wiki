Welcome to the Test wiki!

[Presets/Templates](https://github.com/spark710/Test/wiki#presetstemplates)

TESTIEE TEST

Github markdown syntax - [https://github.github.com/gfm/](https://github.github.com/gfm/)

Good Github wiki example - [https://github.com/Netflix/Hystrix/wiki](https://github.com/Netflix/Hystrix/wiki)

## Presets/Templates
'''
**Function Name** : Temperature Estimation
**Programs** : All EA4 Programs Including Brush  (G2KCA, T1XX, T3, T6, BMW FAAR WE, FIAT 332, GAC A26, GAC A90, A100, Geely, BYD, CN200)
| **Input**                                   | **Output**                                 |
| -------------                               | -------------                                |
| &#x1F536; Ambient Temperature   | Assist Mechanism Temperature |
<ins>Ambient Temperature valid</ins>  | Motor FET Temperature |
&#x1F53A; Assist Mechanism Temperature Estimated Disable | Motor Winding Temperature |
Dual ECU Mitigation Enable |Motor Magnet Temperature |
Motor and Thermal Protection LoA bitpack Signal
ECU Temperature Filtered
Engine Oil Temperature
Engine Oil Temperature Valid
Handwheel Velocity
Ignition Time Off
Estimated Motor Peak Current
Vehicle Time Valid

**Description**
This function provides the estimates of temperature of key motor circuit parameters, namely the power transistor Silicon resistance, motor Copper winding resistance and the motor BEMF coefficient, and if required, for the Assist Mechanism. The temperature estimation is achieved by measuring the controller temperature and using it as an input to a simple lumped parameter system model to estimate the temperatures of the physical parameters which affect the motor circuit parameter values. Additional inputs, namely the Engine and Ambient Temperatures and the Handwheel Velocity, are required to obtain the Assist Mechanism temperature estimate. The design is able to switch between two sets of calibrations based on single ECU or dual ECU mode of operation.
'''
