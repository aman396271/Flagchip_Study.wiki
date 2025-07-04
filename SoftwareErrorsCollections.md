# syscall报错
如
```C
undefined reference to `_sbrk'
undefined reference to `_close'
undefined reference to `_lseek'
undefined reference to `_read'
undefined reference to `_fstat'
undefined reference to `_isatty'
```
![image](https://github.com/user-attachments/assets/82c8dccb-47b6-4b0c-81bc-b4a601a5a2b0)
勾选不使用syscall

# 进入DefaulrISR的原因

1、FTUn_IRQHandler参数错误
2、数组溢出，如需初始化10个外设时钟，而数组大小只有9













# End