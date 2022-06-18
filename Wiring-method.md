Below we will take the first motor as an example, and the connection method of the second motor related signals is the same.

# 1.Wiring method of using the mircocontroller to control motor rotation

The wiring method of using the microcontroller to control the rotation of the motor is shown in below. The power supply of the microcontroller and the control signal power supply of the driver board should share the ground, but do not share the ground with the motor power supply PGND. When using a 5V microcontroller, the driver board +5V is connected to the power supply +5V; when using a 3.3V microcontroller, the driver board +5V is connected to the power supply +3.3V. The control signals of the single-chip microcomputer and the driver board can share a power supply or power supply independently (but must share the ground). ENA is connected to a GPIO or PWM output port of the microcontroller. When ENA is high, the driver board is enabled, and the forward and reverse rotation or braking is valid. If it is a PWM signal, the motor can be adjusted; when it is low, the drive board is disabled, and the motor interface has no output. IN1 and IN2 are connected to the two GPIOs of the microcontroller (it can support any IO port of the 51 microcontroller, no pull-up resistor is required) to control the forward and reverse rotation and braking of the motor. The control signal logic is shown in Table 1 and Table 2.

![](https://github.com/makerbase-mks/MKS-H2407ND/blob/main/image/Wiring%201.png)

