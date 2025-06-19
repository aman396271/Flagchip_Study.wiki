# FlashDriver
`Sync=>Async=>interrupt=>Cache=>ECC=>FEE`
## Flash读写基础知识
![image](https://github.com/user-attachments/assets/7a7111c8-b4e0-4395-a303-0d5510711fa6)
写入前必须擦除；读写的最小单位是sector(对于FC4150F2M，sector大小为8KB)；最小的写入单位是8byte(写入前需擦除至少1sector)；支持最高30MHz的读取频率

## Synchronous 同步读写















#1