# 概要
DMA(Direct Memory Access)
![image](https://github.com/user-attachments/assets/e9d43619-8cb2-4c95-8090-3cb824d793ef)

## 单次转换
<img width="1095" height="852" alt="image" src="https://github.com/user-attachments/assets/1828c011-a604-442c-a2d4-f9eda8a162f0" />


# 使用DMA接收WSS数据
WSS(Wheel Speed Sensor,轮速传感器)

## SDK版
### 单次转换
```C
    s_tDmaChannel0Cfg.pSrcBuffer        = &FTU4->CONTROLS[1].CSCn;
    s_tDmaChannel0Cfg.eSrcDataSize		= DMA_TRANSFER_SIZE_4B;
    s_tDmaChannel0Cfg.eSrcIncMode       = DMA_INCREMENT_DATA_SIZE;
    s_tDmaChannel0Cfg.bSrcBlockOffsetEn = 0U;
    s_tDmaChannel0Cfg.bSrcAddrLoopbackEn= 1U;

    s_tDmaChannel0Cfg.pDestBuffer        	= &sWSS.ChannelReg[0];
    s_tDmaChannel0Cfg.eDestDataSize			= DMA_TRANSFER_SIZE_4B;
    s_tDmaChannel0Cfg.eDestIncMode       	= DMA_INCREMENT_DATA_SIZE;
    s_tDmaChannel0Cfg.bDestAddrLoopbackEn 	= 0U;
    s_tDmaChannel0Cfg.bDestAddrLoopbackEn 	= 1U;

    s_tDmaChannel0Cfg.u32BlockSize      = 8U;
    s_tDmaChannel0Cfg.u16BlockCount     = 1U;
    s_tDmaChannel0Cfg.s32BlockOffset  	= 0U;

	s_tDmaChannel0Cfg.bAutoStop				= 0U;
	s_tDmaChannel0Cfg.bSrcCircularBufferEn	= 0U;
	s_tDmaChannel0Cfg.u32SrcCircBufferSize	= 0U;
	s_tDmaChannel0Cfg.bDestCircularBufferEn	= 0U;
	s_tDmaChannel0Cfg.u32DestCircBufferSize = 0U;
	s_tDmaChannel0Cfg.bInnerChannelChain  	= 0U;

	s_tDmaChannel0Cfg.eTriggerSrc = DMA_REQ_FTU4_OR_CH0_CH7;

	s_tDmaChannel0Cfg.bTransferCompleteIntEn  = 1U;
	s_tDmaChannel0Cfg.pTransferCompleteNotify = DMA_TransferCompleteCallback;
	s_tDmaChannel0Cfg.bTransferErrorIntEn     = 1U;
	s_tDmaChannel0Cfg.pTransferErrorNotify    = DMA_ErrorCallback;

    DMA_InitChannel(&g_ch0tDmaHandle, &s_tDmaChannel0Cfg);

    DMA->CFG[0].NBYTES.ILOFFYES = (1<<31) | (1<<30) | 4;    s_tDmaChannel0Cfg.pSrcBuffer        = &FTU4->CONTROLS[1].CSCn;
    s_tDmaChannel0Cfg.eSrcDataSize		= DMA_TRANSFER_SIZE_4B;
    s_tDmaChannel0Cfg.eSrcIncMode       = DMA_INCREMENT_DATA_SIZE;
    s_tDmaChannel0Cfg.bSrcBlockOffsetEn = 0U;
    s_tDmaChannel0Cfg.bSrcAddrLoopbackEn= 1U;

    s_tDmaChannel0Cfg.pDestBuffer        	= &sWSS.ChannelReg[0];
    s_tDmaChannel0Cfg.eDestDataSize			= DMA_TRANSFER_SIZE_4B;
    s_tDmaChannel0Cfg.eDestIncMode       	= DMA_INCREMENT_DATA_SIZE;
    s_tDmaChannel0Cfg.bDestAddrLoopbackEn 	= 0U;
    s_tDmaChannel0Cfg.bDestAddrLoopbackEn 	= 1U;

    s_tDmaChannel0Cfg.u32BlockSize      = 8U;
    s_tDmaChannel0Cfg.u16BlockCount     = 1U;
    s_tDmaChannel0Cfg.s32BlockOffset  	= 0U;

	s_tDmaChannel0Cfg.bAutoStop				= 0U;
	s_tDmaChannel0Cfg.bSrcCircularBufferEn	= 0U;
	s_tDmaChannel0Cfg.u32SrcCircBufferSize	= 0U;
	s_tDmaChannel0Cfg.bDestCircularBufferEn	= 0U;
	s_tDmaChannel0Cfg.u32DestCircBufferSize = 0U;
	s_tDmaChannel0Cfg.bInnerChannelChain  	= 0U;

	s_tDmaChannel0Cfg.eTriggerSrc = DMA_REQ_FTU4_OR_CH0_CH7;

	s_tDmaChannel0Cfg.bTransferCompleteIntEn  = 1U;
	s_tDmaChannel0Cfg.pTransferCompleteNotify = DMA_TransferCompleteCallback;
	s_tDmaChannel0Cfg.bTransferErrorIntEn     = 1U;
	s_tDmaChannel0Cfg.pTransferErrorNotify    = DMA_ErrorCallback;

    DMA_InitChannel(&g_ch0tDmaHandle, &s_tDmaChannel0Cfg);

    DMA->CFG[0].NBYTES.ILOFFYES = (1<<31) | (1<<30) | 4;
```
关于单次传输










#End