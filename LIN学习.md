# 3 LIN（Local Interconnect Network）
## 基础概念
使用CAN总线会使成本增高和总线负载增大，使用LIN成本更低，连接ECU与CAN总线实现交互
工作流程
![image](https://github.com/user-attachments/assets/17b2a82e-cc64-4b50-a295-4df52f2649bb)
LIN的物理层及串口，经LIN收发器后，单线实现通信
![image](https://github.com/user-attachments/assets/ae5dc7d5-2857-4b10-8752-94a61393c2da)
LIN的通信电平规范，显性为0，隐性为1，对于发送节点，总线物理电平小于20%为显性，总线物理电平大于80%为隐性；对于接收节点，总线物理电平小于40%为显性，总线物理电平大于60%为隐性。
![image](https://github.com/user-attachments/assets/969d7c6f-b5c0-4923-bea1-78a2dcc564fa)
*LIN总线的同步*
**初始同步，LIN主节点在每次报文开始时，开始同步，设备空闲时，逻辑为1，当开始发送时，主节点向总线发送间隔场(Sync-Break-Field)和同步场(Sync-Field)来同步，间隔场由至少13个显性位(0)和1个隐性位(1)组成，同步场数据位0x55**
![image](https://github.com/user-attachments/assets/978980b4-8bc9-4aed-9a63-7c1a6d904b51)
**当接收到同步信号后，从节点测量同步场起始位到停止位的时间，并将该时间/8，测得位时间**
![image](https://github.com/user-attachments/assets/346b8e42-4d9a-4e70-8ee1-2ca2cdc573cc)
*LIN重同步*
**由于时钟会出现一定的偏差，还需要重同步实现精准的同步，以串口起始位下降沿为参考**
![image](https://github.com/user-attachments/assets/e9a3e9fe-ee82-4371-9338-ff1419d45f27)

## 通信原理
主从模式，数据内容为Header+Response，主机根据Schedule发送Header，从机接收或回应Response
一条 LIN 总线连接 1 个主节点 + 最多 15 个从节点
![image](https://github.com/user-attachments/assets/08c1caca-d016-4ce9-bc34-49cd2570c29f)
![image](https://github.com/user-attachments/assets/a23a9156-246e-4006-99ab-32707e87a7eb)
##帧结构
Sync-Break_Field(同步间隔场)+Sync-Field(同步场)+Protedcted-Identifier(PID)
![image](https://github.com/user-attachments/assets/dc37313e-87b6-406c-8f2f-e52ba926be9b)
PID
![image](https://github.com/user-attachments/assets/3a6d4cab-9923-46ea-9f4b-fa1a4c581fbf)
![image](https://github.com/user-attachments/assets/ffae8867-b93c-4ca8-9bd6-b06b679b3cd8)
Response
![image](https://github.com/user-attachments/assets/53ea740e-fc65-41d6-b8fa-13b761e9be3f)
![image](https://github.com/user-attachments/assets/6da8927a-ccd5-4bae-a223-9001bd90782d)

## 时机调度表
![image](https://github.com/user-attachments/assets/c7183b98-f4be-4d17-8369-93e6f3a69bdb)
 
## 报文类型

![image](https://github.com/user-attachments/assets/c808dd33-5fd3-4210-8e9d-2c487ff69811)
















##1