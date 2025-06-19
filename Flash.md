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
读写地址及Sector、最小写入大小配置
```C
#define USER_STORAGE_START_ADDRESS	0x00180000U	//0x00200000-0x00180000=512Kb
#define FLASH_SECTOR_SIZE			0x2000U		//8Kb
#define FLASH_WRITE_MIN_SIZE		0x08		//8byte
```

根据芯片类型自动初始化
```C
FLASHDRIVER_Init();
```

设置读写地址和长度，先进行擦除
```C
	tFlashParam.u32Address = USER_STORAGE_START_ADDRESS;
	tFlashParam.u32Length = FLASH_SECTOR_SIZE;
	async_status = FLASHDRIVER_SyncErase(&g_tFlashHandle, &tFlashParam);
```
*在代码* `FLASH_DRIVER_ParamType tFlashParam = {.pData = fls_test_buff_w}` *其中由于显式初始化的原因，除pData外的结构体成员会被初始化为0，避免野指针出现，若单个赋值，如果有变量忘记赋值，容易出现野指针进入HardFault*

配置写入地址和长度，进行写入
```C
    tFlashParam.u32Address = USER_STORAGE_START_ADDRESS;
    tFlashParam.u32Length = FLASH_WRITE_MIN_SIZE*10;
    async_status = FLASHDRIVER_SyncWrite(&g_tFlashHandle, &tFlashParam);
```














#1