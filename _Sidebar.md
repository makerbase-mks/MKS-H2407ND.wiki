# Interface definition and wiring method
## 1.Interface definition 
![](https://github.com/makerbase-mks/MKS-H2407ND/blob/main/image/Interface.png)
## 2.Control signal interface
![](https://github.com/makerbase-mks/MKS-H2407ND/blob/main/image/Control%20signal%20interface.png)

 +5V and GND are the control signal power supply, if the control signal is 3.3V, then +5V is connected to 3.3V; ENA and ENB are the enable signals of motor interface 1 and motor interface 2 respectively, which can be externally connected to PWM; IN1~IN4 are two channels Motor forward and reverse rotation, brake control signal. The control logic is shown in Table 1 and Table 2.  0 is low, 1 is high, × is any level, and it is high when floating.