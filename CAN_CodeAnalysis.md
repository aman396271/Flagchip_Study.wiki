# 2 基于SDK的CAN收发代码解析
## 初始化
### PIN初始化(以CAN0为例)
首先是关于引脚复用初始化，如CAN0使用了FC4150的PTA27(CAN0_TX),PTA28(CAN0_RX)
```C
    /* Port A28: MUX = ALT5, CAN0_RX */
    tInitStruct.u32PortPins = PORT_PIN_28;
    tInitStruct.uPortPinMux.u32PortPinMode = PORTA_28_FLEXCAN0_RX;
    tInitStruct.ePortGpioDir = PORT_GPIO_IN;
    tInitStruct.bPullEn = false;
    tInitStruct.ePullSel = PORT_PULL_UP;
    PORT_InitPins(&g_tPORT_A,&tInitStruct);

    /* Port A27: MUX = ALT5, CAN0_TX */
    tInitStruct.u32PortPins = PORT_PIN_27;
    tInitStruct.uPortPinMux.u32PortPinMode = PORTA_27_FLEXCAN0_TX;
    tInitStruct.ePortGpioDir = PORT_GPIO_OUT;
    tInitStruct.ePortGpioLevel = PORT_GPIO_HIGH;
    PORT_InitPins(&g_tPORT_A, &tInitStruct);

```
### 句柄配置,注意，句柄的回调函数不能空着，不然会有空指针报错

```C
FLEXCAN_HandleType  g_tCan0 =
{
    .eInstance = FLEXCAN_INSTANCE_0,
    {
        .eStatusSeq = FLEXCAN_SEQUENCE_DEINIT//初始化CAN控制器的状态
    },
    {
        .pRxBuf = (FLEXCAN_RxMsgType *) &s_aaRxDataBuf[0]//接收buffer
        , .pWakeMsg = NULL
                //各类回调函数声明
		, .pErrorNotify = CAN_Error_CallBack
		, .pFifoIssueNotify = CAN_FifoIssue_CallBack
		, .pTxNotify = CAN_Tx_CallBack
		, .pRxNotify = CAN_Rx_CallBack
		, .pWakeNotify = NULL
    }
};
```

### 配置初始化
*1.MessagreBuffer的初始化*
```C
    FLEXCAN_MbSettingType   aMbList[11];
    FLEXCAN_MbSettingType   *pMb;
    /* tx occupy 7 mbs */
    pMb = &aMbList[0];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 0U;  /* tx polling */
    pMb = &aMbList[1];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 1U;  /* tx interrupt */
    pMb = &aMbList[2];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 0U;  /* tx polling */
    pMb = &aMbList[3];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 1U;  /* tx interrupt */
    pMb = &aMbList[4];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 0U;  /* tx polling */
    pMb = &aMbList[5];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 1U;  /* tx interrupt */
    pMb = &aMbList[6];
    pMb->bIsTxMB = 1U;
    pMb->bEnMBInt = 0U;  /* tx polling */

    /* Rx MB config */
    pMb = &aMbList[7];
    pMb->bIsTxMB = 0U;
    pMb->bEnMBInt = 1U;  /* rx interrupt */
    pMb->eRxFrameType = FLEXCAN_ID_STD;
    pMb->u32RxCanId = (uint32_t)(0x123 + pCanHandle->eInstance);
    pMb->u32RxCanIdMask = 0x7FF;

    pMb = &aMbList[8];
    pMb->bIsTxMB = 0U;
    pMb->bEnMBInt = 0U;  /* rx polling */
    pMb->eRxFrameType = FLEXCAN_ID_STD;
    pMb->u32RxCanId = (uint32_t)(0x234 + pCanHandle->eInstance);
    pMb->u32RxCanIdMask = 0x7FF;

    pMb = &aMbList[9];
    pMb->bIsTxMB = 0U;
    pMb->bEnMBInt = 1U;  /* rx interrupt */
    pMb->eRxFrameType = FLEXCAN_ID_STD;
    pMb->u32RxCanId = (uint32_t)(0x345 + pCanHandle->eInstance);
    pMb->u32RxCanIdMask = 0x7FF;

    pMb = &aMbList[10];
    pMb->bIsTxMB = 0U;
    pMb->bEnMBInt = 0U;  /* rx polling */
    pMb->eRxFrameType = FLEXCAN_ID_STD;
    pMb->u32RxCanId = (uint32_t)(0x456 + pCanHandle->eInstance);
    pMb->u32RxCanIdMask = 0x7FF;
    /* MB配置应用 */
    tInitCfg.tMbCfg.pMBList = aMbList;
    tInitCfg.tMbCfg.u8MBCnt = sizeof(aMbList)/sizeof(aMbList[0]);

```
* FIFO配置 *
```C
    FLEXCAN_FifoFilterType  aFifoList[8];
    FLEXCAN_FifoFilterType  *pFifo;
    tInitCfg.tRxFifoFilterCfg.bEnFifo = 1U;
    /* legacy fifo */
    tInitCfg.tRxFifoFilterCfg.eFifoType = FLEXCAN_LEGACY_FIFO;
    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.bEnFifoDMA = 0U;

    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.bDataAvaliableInt = 0U;  /* legacy fifo data interrupt */
    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.bOverflowInt = 1U;       /* legacy fifo full interrupt */
    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.bWarningInt = 1U;      /* enhanced fifo will be full interrupt */

    pFifo = &aFifoList[0];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x500U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[1];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x510U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[2];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x520U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[3];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x530U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[4];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x540U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[5];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x550U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[6];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x560U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;
    pFifo = &aFifoList[7];
    pFifo->eRxFrameType = FLEXCAN_ID_STD;
    pFifo->u32RxCanId = (uint32_t)(0x570U + pCanHandle->eInstance);
    pFifo->u32RxCanIdMask = 0x7FFU;

    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.pRxFilterFifoList = (FLEXCAN_FifoFilterType *)aFifoList;
    tInitCfg.tRxFifoFilterCfg.tLegacyFifoCfg.u8RxFilterFifoCnt = (sizeof(aFifoList) / sizeof(aFifoList[0]));

```
* 波特率配置 *
```C
    static uint32_t         u32ClkHz;
    u32ClkHz = PCC_GetPccFunctionClock(PCC_CLK_CAN0); //得知CAN0时钟
    /* 在CAN0时钟频率在16M，如果要设置500kHz，计算公式16M/2/(1+8+4+3)*/
    tInitCfg.tNormalBaud.u32Presdiv = 2;
    tInitCfg.tNormalBaud.u32Propseg = 8;
    tInitCfg.tNormalBaud.u32Pseg1 = 4;
    tInitCfg.tNormalBaud.u32Pseg2 = 3;
    tInitCfg.tNormalBaud.u32Rjw = 2;
```
* CANFD及PretendedNetwork配置 *
```C
tInitCfg.bEnFd = FALSE;
tInitCfg.tPnetCfg.bPNetEnable = 0U;
```
初始化配置并开启CAN0
```C
FLEXCAN_Init(pCanHandle, &tInitCfg);
FLEXCAN_Start(pCanHandle); /* Start CAN */
```

## 阻塞发送+中断接收
### Polling
```C
    FLEXCAN_PollingProcess(&g_tCan0);//
    /* Tx Message定义 */
    FLEXCAN_TxMsgType tTxMsg = {0};
    FLEXCAN_ErrorType tRetval;
    uint8_t aData[8] = {1,2,3,4,5,6,7,8};//发送内容
    FCFUNC_FcOwnMemcpy(tTxMsg.aData, aData, sizeof(aData), NULL);//赋值到tTxMsg.aData
    tTxMsg.u32CanId = 0x111U + pCanHandle->eInstance;//CanID
    tTxMsg.u8TxHandle = 0U;//
    tTxMsg.bEnFd = FALSE;//CANFD使能
    tTxMsg.bEnBrs = FALSE;//CANFD bit switch使能
    tTxMsg.u32DataLen = 8;//数据长度
    tTxMsg.eDataType = FLEXCAN_FRAME_DATA;//数据类型
    tTxMsg.eFrameType = FLEXCAN_ID_STD;//帧类型
    tRetval = FLEXCAN_TransmitData(pCanHandle, &tTxMsg);//发送
```
关于`FLEXCAN_PollingProcess`,其有关于发送的操作是函数`FLEXCAN_LL_PollingTx`
```C
static void FLEXCAN_LL_PollingTx(FLEXCAN_HandleType *pCanHandle)
{
    uint8_t             u8MbIndex;
    FLEXCAN_Type        *pCan;
    uint32_t            u32Iflag;

    pCan = (FLEXCAN_Type *)s_aFlexCan_InstanceTable[pCanHandle->eInstance];
    u32Iflag = FLEXCAN_HWA_GetFlag1(pCan) & (pCanHandle->tStatus.aTxPollingMask[0]);
    if(u32Iflag)
    {
        u8MbIndex = 0U;
        while ((u32Iflag != 0U))
        {
            if ((u32Iflag & 0x01U) == 0x01U)
            {
                pCanHandle->tSettings.pTxNotify(pCanHandle, FLEXCAN_LL_GetTxHandleByMbIndex(pCanHandle, u8MbIndex));
                //FLEXCAN_LL_GetTxHandleByMbIndex启用邮箱
                FLEXCAN_HWA_SetFlag1(pCan, 1U<<u8MbIndex);//设置TX发送完成标志位，触发硬件操作
            }

            u8MbIndex++;
            u32Iflag = u32Iflag >> 1;
        }
    }
```








##11