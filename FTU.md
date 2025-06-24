# 定时器溢出中断
## 系统时钟分配
![image](https://github.com/user-attachments/assets/38e2f3ad-f530-435c-87c9-df4c67056b26)
1.SIRC(Slow IRC,慢速内部振荡器)
```C
SCG_SircType tSircStruct =
	{
		.bLock = false,
		.bCm = false,
		.bTrEn = false,
		.bLpen = false,
		.bSten = false,
		.eDivH = SCG_ASYNCCLOCKDIV_BY1,
		.eDivM = SCG_ASYNCCLOCKDIV_BY4,
		.eDivL = SCG_ASYNCCLOCKDIV_BY4,
		.u8TrimSrc = (uint8_t)SCG_IRC_TRIMSRC_RESERVE0
	};
    eRetVal = SCG_SetSIRC(&tSircStruct);

    /* Enable SIRC32K  */
    SCG_Sirc32kType tSirc32kCfg =
    {
    	.bLock = false
    };
    eRetVal = SCG_EnableSIRC32K(&tSirc32kCfg);
```

2.SOSC(Secondary OSC,外部晶振输入),外部晶振通常为24MHz
FOSC：Frequency Oscillator（频率振荡器）
```C
SCG_FoscType tFoscStruct =
	{
		.bLock = false,
		.bCm = true,
		.bCmre = false,
		.bSten = false,
		.bBypass = false,
		.eDivH = SCG_ASYNCCLOCKDIV_BY1,
		.eDivM = SCG_ASYNCCLOCKDIV_BY4,
		.eDivL = SCG_ASYNCCLOCKDIV_BY8,
		.u8Eocv = 0x4
	};
	eRetVal = SCG_EnableFOSC(&tFoscStruct);
```

3.PLL将FOSC放大为高频主时钟,外部晶振24MHz，需要150MHz，PLL硬件分频为2，则`24/4*50/2=150`
```C
	SCG_Pll0Type tPll0Cfg =
	{
		.bCm = true,
		.bCmre =false,
		.bLock = false,
		.bSten = true,
	    .eSrc = SCG_PLL0SOURCE_FOSC,

#if SCG_POSTDIV_SUPPORT  /* FC41501MS PLL0 is different */
		/* output clock is 24/8*100/2=150Mhz */
	    .ePrediv = SCG_PLL0PREDIV_BY8,
		.eMult =  84U,
		.ePstDiv = SCG_PLLPSTDIV_BY2,
#else
	    .ePrediv = SCG_PLL0PREDIV_BY4,
	    .eMult =  SCG_PLL0MULTIPLY_BY50,
#endif
	    .eDivH = SCG_ASYNCCLOCKDIV_BY1,
	    .eDivM = SCG_ASYNCCLOCKDIV_BY2,
		.eDivL = SCG_ASYNCCLOCKDIV_BY4
	};
	eRetVal = SCG_EnablePLL0(&tPll0Cfg);
```
4.系统主时钟分配
```C
	/* Set system clock  */
	SCG_ClockCtrlType tClockCtrlCfg =
	{
	    .bSysClkMonitor = true,
		.eSrc = SCG_CLOCK_SRC_PLL0,
		.eDivCore = SCG_CLOCK_DIV_BY1,
		.eDivBus = SCG_CLOCK_DIV_BY2,
		.eDivSlow = SCG_CLOCK_DIV_BY4,
	};
	eRetVal = SCG_SetClkCtrl(&tClockCtrlCfg);
```

5.FIRC(Fast IRC,内部高速时钟)
```C
	/* Enable FIRC clock, DIVH=DIV1(96M), DIVM=DIV2(48M), DIVL=DIV4(24M) */
    SCG_FircType tFircCfg =
    {
        .bLock = false,
        .bCm = false,
        .bTrEn = false,
        .bSten = false,
        .eDivH = SCG_ASYNCCLOCKDIV_BY1,
        .eDivM = SCG_ASYNCCLOCKDIV_BY2,
        .eDivL = SCG_ASYNCCLOCKDIV_BY4,
        .u8TrimSrc = (uint8_t)SCG_IRC_TRIMSRC_RESERVE0
    };
    eRetVal = SCG_EnableFIRC(&tFircCfg);
```

5.NVM时钟源配置(通常使用FIRC)
```C
eRetVal = SCG_SetNvmClk(SCG_NVMCLK_SRC_FIRC);
```

根据以上时钟分配
```
FOSC (外部晶振)：24 MHz（板载晶振频率）

PLL0：以FOSC为输入，经过预分频、倍频和后分频，产生150 MHz主时钟（示例中24/4*50/2=150MHz）

系统时钟分频：

Core Clock = PLL0 / 1 = 150 MHz

Bus Clock = PLL0 / 2 = 75 MHz

Slow Clock = PLL0 / 4 = 37.5 MHz

内部IRC时钟：

SIRC（慢IRC）：12 MHz / 4 = 3 MHz（中间级分频）

FIRC（快IRC）：96 MHz / 2 = 48 MHz / 4 = 24 MHz（中间级分频）

NVM（非易失性存储器）时钟源：配置为FIRC（24 MHz）
```
## 外设时钟分配
SDK所提供的PCC时钟初始化代码
```C

void Bsp_PCC_Init(void)
{
    uint8_t i;

    static PCC_CtrlType BSP_PCC_Config[] =
    {
        {PCC_CLK_PORTA, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {PCC_CLK_PORTB, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {PCC_CLK_PORTC, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {PCC_CLK_PORTD, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {PCC_CLK_PORTE, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {EXAMPLE_FTU_PCC, true, PCC_CLKGATE_SRC_OFF, PCC_CLK_DIV_BY1},
        {EXAMPLE_DEBUG_UART_PCC, true, PCC_CLKGATE_SRC_FOSCDIV, PCC_CLK_DIV_BY1},
    };

    for (i = 0U; i < sizeof(BSP_PCC_Config) / sizeof(PCC_CtrlType); i++)
    {
        PCC_SetPcc(&BSP_PCC_Config[i]);
    }
}
```
有关于外设具体时钟源的设定
```C
typedef enum
{
    PCC_CLKGATE_SRC_OFF        = 0U,  /**< clock source off  */
    PCC_CLKGATE_SRC_FOSCDIV    = 1U,  /**< clock source FOSCDIV  */
    PCC_CLKGATE_SRC_SIRCDIV    = 2U,  /**< clock source SIRCDIV  */
    PCC_CLKGATE_SRC_FIRCDIV    = 3U,  /**< clock source FIRCDIV  */
    PCC_CLKGATE_SRC_RESERVE0   = 4U,  /**< clock source reserve0  */
    PCC_CLKGATE_SRC_RESERVE1   = 5U,  /**< clock source reserve1  */
    PCC_CLKGATE_SRC_PLL0DIV    = 6U,  /**< clock source PLL0DIV  */
    PCC_CLKGATE_SRC_RESERVE2   = 7U   /**< clock source reserve2  */
} PCC_ClkGateSrcType;
```
![image](https://github.com/user-attachments/assets/987f1214-f3d3-4646-8fa4-14df2757050b)
时钟源的que'di确定取决于PCC[MUX]的设定，即PCC_ClkGateSrcType中的内容

目前FTU的时钟源处于关闭状态，为使之能够工作，将时钟源改为PCC_CLKGATE_SRC_SIRCDIV，即12MHz
```C
PCC_CtrlType  FTU_PCC_Config[0] = {EXAMPLE_FTU_PCC, true, PCC_CLKGATE_SRC_SIRCDIV, PCC_CLK_DIV_BY1}
PCC_SetPcc(&FTU_PCC_Config[0]);
```

## FTU代码配置
预期设置一个500ms的定时器，每500ms实现LED闪烁,1分频，`OverFlowValue=T*fclk/Prescaler-1`，OverFlowValue=46875-1，T单位为s
```C
void Bsp_Ftu_Init(void)
{
	FTU_CommonType    tInitConfig;
	tInitConfig.eClkSrc = FTU_PCC_CLK;//时钟来源
	tInitConfig.ePrescaler = FTU_DIV_128;//分频
        tInitConfig.u32OverflowValue = 46875- 1;//溢出数
	tInitConfig.u32InterruptMask = FTU_INTR_MASK_OVERFLOW;//溢出中断
	tInitConfig.pOverflowCallback = Bsp_FTU_OverflowCallback;//回调函数
	g_tFtuHandle.eInstance = FTU_INSTANCE_0;
	FTU_CommonInit(&g_tFtuHandle, &tInitConfig);
}
```

注意，u32OverflowValue 不得超过0xFFFF
```C
        if ((uint32_t)pFtuHandle->eInstance >= FTU_INSTANCE_COUNT)
	{
		FTU_ReportDevError(FTU_COMMON_INIT_ID, FTU_E_PARAM_INSTANCE);
	}
	else if (pCommonStruct->u32OverflowValue > FTU_GET_MAX_COUNTER(s_pFtuBasePtrs[pFtuHandle->eInstance]))//最大值为0xFFFF
	{
		FTU_ReportDevError(FTU_COMMON_INIT_ID, FTU_E_PARAM_COUNT);
	}
```

# 实际应用
## PWM输出
首先确定具体的输出引脚，如FC4150开发板上的LED0，引脚号为PTC30，其对应的FTU引脚为(FTU5_CH4),即FTU5的Channel4
在PORT设置中启用复用功能
```C
    tInitStruct.u32PortPins = EXAMPLE_LED0_PIN;
	tInitStruct.uPortPinMux.u32PortPinMode = PORTC_30_FTU5_CH4;
	tInitStruct.bPullEn = false;
	tInitStruct.bDrvStrengthEn = true;
	tInitStruct.u8PassiveFilterEn = false;
    tPortHandle.eInstance = EXAMPLE_LED0_PORT;
	PORT_InitPins(&tPortHandle, &tInitStruct);
```
在FTU功能中开启其PWM功能
*首先要使能FTU5的时钟*
```C
FTU5_PCC_Config[1] = {FTU5_PCC, true, PCC_CLKGATE_SRC_SIRCDIV, PCC_CLK_DIV_BY1};
PCC_SetPcc(&FTU5_PCC_Config[0]);
```
*初始化FTU5,并初始化PWM*
```C
void Bsp_Ftu_Init(void)
{
	FTU_CommonType    tInitConfig;
	FTU_PwmModeType   tPwmModeConfig;
	FTU_PwmChannelType tPwmChannel = {0};
	tPwmModeConfig.pPwmChannels = &tPwmChannel;

	tInitConfig.eClkSrc = FTU_PCC_CLK;//时钟来源
	tInitConfig.ePrescaler = FTU_DIV_8;//分频
        tInitConfig.u32OverflowValue = FTU5_OFV - 1;//溢出数
	tInitConfig.u32InterruptMask = FTU_INTR_MASK_OVERFLOW;//溢出中断
	tInitConfig.pOverflowCallback = Bsp_FTU_OverflowCallback;//回调函数
	g_tFtuHandle.eInstance = FTU_INSTANCE_5;
	FTU_CommonInit(&g_tFtuHandle, &tInitConfig);

	tPwmModeConfig.eUpdateMode = FTU_PWM_UPDATE_END_PERIOD;
	tPwmModeConfig.eAlignedMode = FTU_EDGE_ALIGNED_PWM;
	tPwmModeConfig.u32PwmPeriod = PWM_PERIOD;
	tPwmModeConfig.u32ChannelCount = 1;
	tPwmModeConfig.pPwmChannels->u8Channel = FTU_CHANNEL_4;
	tPwmModeConfig.pPwmChannels->u32PwmDuty = 0;//占空比
	tPwmModeConfig.pPwmChannels->ePinMode = FTU_PWM_HIGH_TRUE_PULSE;
	tPwmModeConfig.pPwmChannels->bDeadtimeEnable = false;
	tPwmModeConfig.pPwmChannels->u32ChannelDeadtime = 0;
	tPwmModeConfig.pPwmChannels->u32PhaseShift = 0;
	tPwmModeConfig.pPwmChannels->bLinkMode = false;
	tPwmModeConfig.pPwmChannels->bLinkChannelComplement = false;
	FTU_PwmModeInit(&g_tFtuHandle, &tPwmModeConfig);
}
```
实现呼吸灯操作
```C
void Bsp_FTU_OverflowCallback(FTU_HandleType *pHandle)
{
	if(pHandle->eInstance == FTU_INSTANCE_5)
	{
		FTU_PwmDutyUpdateType   tPwmDutyChange;
		static uint32_t duty = 0;
		tPwmDutyChange.u8Channel = FTU_CHANNEL_4;
		tPwmDutyChange.u32PhaseShift = 0;
		tPwmDutyChange.bUpdate = true;
		if(duty < PWM_PERIOD-1)
		{
			duty += 1;
		}
		else
		{
			GPIO_Toggle(EXAMPLE_LED2_GPIO, EXAMPLE_LED2_PIN);
			duty = 0;
		}
		tPwmDutyChange.u32Duty = duty;
		FTU_PwmUpdateDuty(&g_tFtuHandle, &tPwmDutyChange);
	}
}
```


# 定时器通道产生触发源
由FTU特性中描述`FTU channels can be selected to generate a trigger pulse`，`The FTU can generate multi triggers to trigger other peripherals on SoC. The width of these triggers is one FTU input clock`











#1