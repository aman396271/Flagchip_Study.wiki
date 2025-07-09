# 概述
*内容大部分来自于NXP-AN12323*
`A bootloader is a piece of firmware that resides in microcontroller’s Nonvolatile Memory (NVM), that handles the updates of the application program or data.`Bootlader是驻留在NVM中一块处理应用程序和数据更新的固件
*更新流程图*
![image](https://github.com/user-attachments/assets/828b0e01-547d-473c-ab03-5178f83ab2c2)
## 如何确认最旧的映像
`When the bootloader starts, it searches for the app key in the application header. It first reads the content
of the last address of the header one, if nothing is found in that location, then the new address to allocate
the upcoming firmware is that location. In case an app key is found in image one header, then the
content of the firmware header two is read, if no app key is found the new address to allocate the
upcoming firmware is image two location. When an app key is found in both headers, then the
firmware’s version is read to determine the oldest one. The location of the oldest firmware is then where
the upcoming firmware is allocated.
In case there is no update requested by a host within a defined timeout after reset (e.g. 4 seconds), the
bootloader jumps to the flash location with the newest firmware. For an eventual case in which neither
of the headers has the app key, this means that there is no valid firmware, the timeout is then
disregarded, and the bootloader stays waiting for update requests from the host. Figure 11 shows the
steps of the boot process.` 根据A/B映像的头来确认














# End
