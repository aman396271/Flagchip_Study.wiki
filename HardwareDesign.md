# HS PAD
##HSPAD软件配置为输出，复位期间会有非预期的5uS低电平脉冲,可能会影响外部电路的工作状态
目前建议：
1、不可以作为CAN TX
2、不可以作为PWM OUT
3、不可以作为UART TX
4、作为GPIO输出要谨慎，具体看外部电路行为，尽量避免
5、作为SPI，I2C要小心，SPI不要做CS
6、LIN TX理论上不影响，如果可以避开最佳

# 32K晶振引脚
一般做输入不做输出,作为32k晶体输入脚，作为GPIO功能时，需要把32K的OSC clock 的使能配置为disable，Oscillator配置为bypass；

















# End