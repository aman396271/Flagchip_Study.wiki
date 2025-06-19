# FlashDriver
`Sync=>Async=>interrupt=>Cache=>ECC=>FEE`
## Flash API(Chapter 58)
![image](https://github.com/user-attachments/assets/7a7111c8-b4e0-4395-a303-0d5510711fa6)
`In the FC4150F2M, FLASH is divided into program flash (2MB) and data flash (256KB). Program flash is composed of a block, and a block is divided into 256 sectors, that is, the size of a sector is 8KB. Data flash is composed of a block, and a block is divided into 32 sectors, that is, the size of a sector is 8KB. Sector is the smallest unit of FLASH erase`
写入前必须擦除；读写的最小单位是sector(对于FC4150F2M，sector大小为8KB)；最小的写入单位是8byte(写入前需擦除至少1sector)；支持最高30MHz的读取频率

## Memory Map
` The FC4150F2M has 2 MB PFlash, 256 KB data flash (DFlash), and 256 KB SRAM`
![image](https://github.com/user-attachments/assets/09f7a32c-e632-4f50-bf64-0ffd8e2b50a4)
FC4150F2M，其PFlash地址范围为0x00000000-0x00200000，其NVR的地址范围为0x01000000-0x01002000，其DFlash地址范围为0x01100000-0x01118000

## Synchronous 同步读写
设置读写地址和长度，先进行擦除
```C
#define TEST_BUFF_LEN           160
uint8_t fls_test_buff_w[TEST_BUFF_LEN];
    FLASH_DRIVER_ParamType tFlashParam = {.pData = fls_test_buff_w};
    tFlashParam.u32Address = PFLASH_SIZE - PFLASH_ERASE_SECTOR_SIZE;
    tFlashParam.u32Length = PFLASH_ERASE_SECTOR_SIZE;
    FLASHDRIVER_SyncErase(&g_tFlashHandle, &tFlashParam);
```
配置写入地址和长度，进行写入
```C
    tFlashParam.u32Address = PFLASH_SIZE - PFLASH_ERASE_SECTOR_SIZE;
    tFlashParam.u32Length = TEST_BUFF_LEN;
    FLASHDRIVER_SyncWrite(&g_tFlashHandle, &tFlashParam);
```














#1