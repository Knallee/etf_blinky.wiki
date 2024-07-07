# PWR button errors

Sometimes the MCU resets, and there is 0.3V on some pins when it should be 0.

VBat = 3.3V
5V3 = 4.8V (make sense since we use 680k instead of 787k)
5V_D = 3.3V (good since we used the wrong VREG)
5V_A = 3.3V (same as above)