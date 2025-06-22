# 概要
`该 ADC 是一款 12 位精度的逐次逼近 (SAR) 模数转换器。它拥有多达 38 个通道，可测量来自 32 个外部模拟源和 5 个内部模拟源的信号。各通道的 A/D 转换可以单次、连续或非续模式进行。结果数据存储在 FIFO 或结果寄存器中，格式可以是左对齐或右对齐。`
![image](https://github.com/user-attachments/assets/cbc10643-903e-4e37-9fd5-6510a99c26dc)
![image](https://github.com/user-attachments/assets/80154e2e-263d-4d1e-a602-b5f84e2fd57a)
`默认ADC是Disenable状态，需要Set ADEN=1 enable ADC，ADRDY标志着ADC是否就绪`
` ADDIS=1会disable ADC，并将ADC调整至power down mode，ADEN和ADDIS会在ADC完全disable是硬件清除 `
` ADSTART=1和外部触发时间是ADC转换的开启 `
















#1
