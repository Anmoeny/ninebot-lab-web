# 九号仪控 Web（NinebotLab Web）

纯本地单文件网页版 BLE 工具，使用 Web Bluetooth 直接连接九号车辆，全程不上传数据。

## 功能

- 密钥认证 / 按键配对（密钥保存在浏览器 localStorage，按车辆 SN 索引）
- 固件版本读取（仪表 / MCU / BMS / ECU）
- DIS 控制器固件刷写、TFT 仪表固件刷写（Encryption2 加密 + CRC 校验，TFT 断点续传）
- 救砖模式（无密钥按键配对后直接刷写）
- 刷写记录自动备份在浏览器 IndexedDB

## 未包含

- root 读取本机车辆库
- 氛围灯工坊
- 在线固件下载
- TFT 的 Wi-Fi 高速通道（浏览器无法实现）

## 使用要求

Android / 桌面版 Chrome 或 Edge，需要 HTTPS 环境（GitHub Pages 已提供）并授予蓝牙权限。

## 说明

界面按 COUI 17（ColorOS 17）深色设计规范实现；底部页签与状态栏为悬浮胶囊，滑到页面最底部自动隐藏。

写错固件会让控制器或仪表无法启动，请自备与车型匹配的固件并保持车辆通电。
