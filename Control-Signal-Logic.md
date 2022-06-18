# Table 1 Motor Interface 1 Control Signal Logic
|IN1| IN2 | ENA | OUT1、OUT2 OUTPUT | 
|------------|--------------------|--------------------|--------------------|
| 0 | 0 | × | Brake |
|1| 1 | × | Float |
|1| 0 | PWM | Forward speed |
|0| 1 | PWM | Reverse speed |
|1| 0 | 1 | Full speed forward |
|0| 1 | 1 | Full speed reverse |
# Table2 Motor Interface 2 Control Signal Logic
|IN3| IN4 | ENB | OUT3、OUT4 OUTPUT | 
|------------|--------------------|--------------------|--------------------|
| 0 | 0 | × | Brake |
|1| 1 | × | Float |
|1| 0 | PWM | Forward speed |
|0| 1 | PWM | Reverse speed |
|1| 0 | 1 | Full speed forward |
|0| 1 | 1 | Full speed reverse |