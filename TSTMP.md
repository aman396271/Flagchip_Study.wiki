# 概要
![image](https://github.com/user-attachments/assets/6f3dbf7c-35d1-4263-b187-fc937157b172)
# 配置
## 时钟
![image](https://github.com/user-attachments/assets/065726cd-f49f-44db-99b0-2d44ad04ede1)
根据时钟树，FC4150F2M的TSTMP的时钟仅来自于InternalClock，故
```C
TSTMP_PCC_Config[1] = {PCC_CLK_TSTMP1, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1};
PCC_SetPcc(&TSTMP_PCC_Config[0]);
```














# End