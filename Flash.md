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

`FLASHDRIVER_Init();`初始化，开启ROM Clock Gating，为使用Flash要开启ROM的时钟门限，因为RM中`Flash API contains several parts, which are all implemented on ROM. The first part contains all API function entry addresses.The second part contains flash parameters`，Flash操作API，部署在ROM中
```C
void FLASHDRIVER_Init(void)
{
    #if SMISC_ROM_CLOCK_GATING_SUPPORT
    SMISC->SYSCGC |= SMISC_SYSCGC_CGCROM(1);
    #endif
}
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

## Asynchronous 异步读写
### 同步与异步擦除对比
同步擦除和异步擦除都是调用API`FLASH_DRV_EraseSector`实现擦除功能，不同的是，同步擦除是一次性以阻塞的方式擦除n个Sector，而异步擦除一次只擦除一个扇区，若擦除n个扇区则需要多次调用，好处是不需要等待，节省资源
### 使用异步读写多sector
借助`static FLASH_StatusType FLASHDRIVER_AsyncEraseCheck(FLASH_DRIVER_ParamType *pFlashParam)`和Fls_Status_t可以获取当前的flash状态
```C
typedef enum
{
    FLASH_ERROR_OK                  =  0x00U,/**< FLASH_ERROR_OK means no error */

    FLASH_ERROR_INVALID_VERSION,             /**< FLASH_ERROR_INVALID_VERSION means rom code api version is not same */
    FLASH_ERROR_FAILED,                      /**< FLASH_ERROR_FAILED means operation is failed */
    FLASH_ERROR_INVALID_PARAM,               /**< FLASH_ERROR_INVALID_PARAM means parameters are invalid */
    FLASH_ERROR_INVALID_ADDR,                /**< FLASH_ERROR_INVALID_ADDR means address is invalid */
    FLASH_ERROR_INVALID_SIZE,                /**< FLASH_ERROR_INVALID_SIZE means size is invalid */
    FLASH_ERROR_INVALID_SEQUENCE,            /**< FLASH_ERROR_INVALID_SEQUENCE means sequence is error */
    FLASH_ERROR_TIMEOUT                      /**< FLASH_ERROR_TIMEOUT means operation is timeout */
} FLASH_StatusType;
```
```C
typedef enum fls_Ret
{
    FLS_IDLE = 0,         /**< Indicate that a function was successfully processed.*/
    FLS_ERASING = 1,      /**< Indicate that a function was NOT successfully processed.*/
    FLS_WRITING = 2,      /**< Indicate that a function was waiting .*/
    FLS_READING = 3,      /**< Indicate that a function was reading */
    FLS_ERASE_ERROR = 4,  /**< Indicate that a function was in erasing error */
    FLS_WRITE_ERROR = 5,  /**< Indicate that a function was in waiting error */
    FLS_PARA_ERROR = 6,   /**< Indicate that a function contains parameter error */
} Fls_Status_t;
```

根据flash的状态，可进行状态机读写
```C

```











#1