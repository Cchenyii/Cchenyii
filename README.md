# 陈嘉奕 · Jiayi Chen

**2027 届通信工程本科生 · 求职方向为嵌入式软件开发**

`C` · `STM32` · `ESP32` · `FreeRTOS` · `ESP-IDF` · `UART DMA` · `TCP/IP` · `MQTT/TLS`

## 旗舰项目 · [STM32 + ESP32 智能家居](https://github.com/Cchenyii/stm32-esp32-smart-home)

STM32F407 运行 FreeRTOS，负责传感器采集、风扇与窗帘联动及本地交互。ESP32 通过 MQTT/TLS 接入 ThingsBoard，负责遥测上报和手机远控。断网时，STM32 继续执行本地控制。

- **板间通信** · UART DMA / IDLE 接收、流式解析与 CRC16 校验。通过会话和命令编号匹配回执、识别重复请求。实机 **15/15 条命令**收到匹配回执。
- **故障恢复与固件维护** · OLED 的 I²C 故障注入后约 **1.6 秒**恢复应答。ESP32 双分区 OTA 已在实板验证正常升级、上传中断、校验失败和启动失败回滚。
- **工程验证** · STM32 阈值已验证断电恢复。C、JavaScript 和 Python 主机回归通过 GitHub Actions 运行。

[系统架构与数据流](https://github.com/Cchenyii/stm32-esp32-smart-home/blob/main/Documents/%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%95%B0%E6%8D%AE%E6%B5%81.md) · [通信协议](https://github.com/Cchenyii/stm32-esp32-smart-home/blob/main/Documents/%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE.md) · [实机验证](https://github.com/Cchenyii/stm32-esp32-smart-home/blob/main/Documents/%E8%BD%AF%E4%BB%B6%E9%AA%8C%E8%AF%81%E8%AE%B0%E5%BD%95.md) · [63 秒演示](https://github.com/Cchenyii/stm32-esp32-smart-home/blob/main/Documents/media/smart-home-demo.mp4?raw=true)

## 专项作品

- [esp32-ab-sensor](https://github.com/Cchenyii/esp32-ab-sensor) · TCP 字节流解析、UART 会话通信与网关 OTA
- [stm32-f407-joystick](https://github.com/Cchenyii/stm32-f407-joystick) · ADC 采样、滤波、FreeRTOS 任务协作与 UART DMA

目前在学习 Linux 系统编程、现代 C++ 和电机控制。
