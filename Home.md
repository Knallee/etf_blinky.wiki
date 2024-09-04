Welcome to the etf_blinky wiki!

# TODO
- Test MIC + ADC
- Order TH components + bags for every student.
- Order AAA batteries + holders
- Switch over from premake to Cmake :(

# Requirements
- Buttons

# System architecture

## Hardware rationale
- Boost converter (tps61023) set to 5.2V due to SK9822 have a max at 5.3V, and also that AAA batteries have a max voltage of around 1.65V, which means that the total voltage is around 5V. The boost regulator output must be higher than this value.
- LDO output shall be 4.5V to have some marginal to the boost.

## Software rationale
- 