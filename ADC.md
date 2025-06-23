# 概要
`该 ADC 是一款 12 位精度的逐次逼近 (SAR) 模数转换器。它拥有多达 38 个通道，可测量来自 32 个外部模拟源和 5 个内部模拟源的信号。各通道的 A/D 转换可以单次、连续或非续模式进行。结果数据存储在 FIFO 或结果寄存器中，格式可以是左对齐或右对齐。`
![image](https://github.com/user-attachments/assets/cbc10643-903e-4e37-9fd5-6510a99c26dc)
![image](https://github.com/user-attachments/assets/80154e2e-263d-4d1e-a602-b5f84e2fd57a)
`默认ADC是Disenable状态，需要Set ADEN=1 enable ADC，ADRDY标志着ADC是否就绪`
` ADDIS=1会disable ADC，并将ADC调整至power down mode，ADEN和ADDIS会在ADC完全disable是硬件清除 `
` ADSTART=1和外部触发时间是ADC转换的开启 `
## 开始转换
在软件模式下是立即进行的，若是有触发，则在下一个触发沿开启；
## 停止正在进行的转换
软件可以通过在 ADC_CONTROL 寄存器中设置 ADSTP = 1 来停止任何正在进行的转换。这将重置 ADC 操作，使 ADC 处于空闲状态，准备进行新的操作。
当软件设置 ADSTP 位时，任何正在进行的转换都会中止。扫描序列也会中止并重置（这意味着重新启动 ADC 将启动一个新的序列）。此过程完成后，ADC 将返回到就绪状态，并且 ADSTP 和 ADSTART 位均由硬件清零。软件必须等到 ADSTP = 0（对于 FC4150F512，则需要另外 3 个 ADC 功能时钟周期）才能开始新的转换。
## 触发检测
`The trigger selection is effective once the software has set bit ADSTART=1.Any hardware triggers which occur while a conversion is ongoing are ignored.If bit ADSTART=0, any hardware triggers which occur are ignored`触发设置在ADSTART=1时奏效；若在转换过程中发生触发事件会被忽略；ADSTART=0时，触发事件会被忽略
## Discontious模式
![image](https://github.com/user-attachments/assets/e1f475bc-dc7c-4025-a117-aad08055e890)
![image](https://github.com/user-attachments/assets/39904475-4a8d-4d5c-ba69-d833e5c35197)

## Bit数
支持8、10、12bit ADC转换，位数越低，转化越快
![image](https://github.com/user-attachments/assets/c7b5e794-006d-4ff4-9ac6-6d640694b94d)
## AVG平均数
支持AVG(ADC Average Function)，在AVG_EN=1使能AVG后，每4-32次(在AVG_LEN设置)做一次平均，结果输出到FIFO or ADC_RESULT
![image](https://github.com/user-attachments/assets/197e67e9-dac3-43cc-8ec2-e753cf1359cf)
## 数据对齐
数据对齐，0:right-align,1:left-align,如下图所示
![image](https://github.com/user-attachments/assets/f3ac7f98-f4f1-4e2a-9d87-e558bbc95f2d)
## Overflow溢出
![image](https://github.com/user-attachments/assets/b2d50c44-20f1-48d2-aa4f-84c3c2f9365d)
溢出后需软件写1`The OVR flag is cleared by software by writing 1 to it.`
在`ADC_CFG1的OVRMOD`可以设置溢出后要保存的数据是旧数据还是新数据

## DMA
![image](https://github.com/user-attachments/assets/33a7b466-6410-4736-a7b3-de6147368570)

## 中断源
![image](https://github.com/user-attachments/assets/d0529e4e-75f5-4ad8-bbde-cdb4a2f4f1e7)

## 低功耗特性
![image](https://github.com/user-attachments/assets/40f5bfea-d336-4423-94cf-611fbd3f94a0)

# Single 单次扫描
## 初始化
### 时钟初始化
![image](https://github.com/user-attachments/assets/499a9e14-87c1-4f7b-8556-0e450fa95619)
SDK中的时钟配置为`{PCC_CLK_ADC0, true, PCC_CLKGATE_SRC_FOSCDIV, PCC_CLK_DIV_BY1}`，时钟源为FOSC_DIVM
![image](https://github.com/user-attachments/assets/f8207b3b-ed27-4a5b-8b57-d2f9e6b9fd1b)
根据时钟树，FOSC在外部晶振为24MHz(Demo板的外部晶振为24MHz)时，SDK设置`tFoscCfg.eDivM = SCG_ASYNCCLOCKDIV_BY4`，则ADC的外设时钟为24/4=6MHz

### 配置初始化
以Demo板引出PIN脚P37，即PTB20为例，其对应ADC为ADC0_SE14
首先是引脚的复用
```C
    g_tPortEHandle.eInstance			= PORT_B;
    tInitStruct.u32PortPins			= PORT_PIN_20;
    tInitStruct.uPortPinMux.u32PortPinMode	= PORTB_20_ADC0_SE14;
    PORT_InitPins(&g_tPortEHandle, &tInitStruct);
```
其次是ADC配置的初始化
句柄定义
```C
ADC_HandleType g_tAdc0Handle =
{
	.eInstance = 	ADC_INSTANCE_0,
};
```
通道定义
```C
ADC_ChannelCfgType Adc0Channels[ADC0_EN_CHANNELS_NUM] =
{
		{.eChannel = ADC_CHANNEL_14,
		 .eSampleTimeOption = ADC_SAMPLE_TIME_OPTION_0},
};
```
初始化
```C
void Bsp_ADC_Init(void)
{
	ADC_InitType tAdc0InitCfg;
	ADC_StatusType Adc0Status;
	g_tAdc0Handle.eInstance             = ADC_INSTANCE_0;
	ADC_InitStructure(&tAdc0InitCfg);	//初始化配置
	tAdc0InitCfg.eSequenceMode = ADC_SEQMODE_SINGLE;//ADC模式
	tAdc0InitCfg.aSampleTimes[0] = 16;//采样时间
	tAdc0InitCfg.eAlign = ADC_ALIGN_RIGHT;//对齐格式
	tAdc0InitCfg.u3AdcFuncClk = PCC_GetPccFunctionClock(PCC_CLK_ADC0);//外设时钟频率
	tAdc0InitCfg.eClockDivider = ADC_CLOCK_DIV_1;//时钟分频
	tAdc0InitCfg.pAdcResultBuffer = Adc0Buffer;//Buffer
	tAdc0InitCfg.bConversionCompleteIntEn = true;//开启转换完成中断
	tAdc0InitCfg.pConvCompleteCallback = Bsp_Adc0_ConversionCompleteCallback;//转换完成回调函数
	tAdc0InitCfg.bOverRunIntEn = false;//关闭溢出中断
	tAdc0InitCfg.bAnalogCmpIntEn = false;//关闭模拟对比中断
	ADC_Init(&g_tAdc0Handle,&tAdc0InitCfg);	//设置初始化
	ADC_InitChannel(&g_tAdc0Handle, Adc0Channels, ADC0_EN_CHANNELS_NUM);	//通道设置初始化
	Adc0Status = ADC_Enable(&g_tAdc0Handle);	//使能ADC
}
```
回调函数
```C
static void Bsp_Adc0_ConversionCompleteCallback(ADC_HandleType *pHandle, const uint32_t *const pResult)
{
	ADC_Start(&g_tAdc0Handle);
}
```
可实现持续扫描并转换

# Single+DMA传输














#1
