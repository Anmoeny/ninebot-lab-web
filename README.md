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

界面按 COUI 17（ColorOS 17）设计规范实现，支持跟随系统 / 浅色 / 深色三种外观模式；底部页签与状态栏为悬浮胶囊，滑到页面最底部自动隐藏。首次打开会弹出使用说明，可在「更多 → 关于」里重新查看。

## 移植声明

- 本项目移植自 Android 版「九号仪控（NinebotLab）」：<https://github.com/Anmoeny/NinebotLab>
- Android 版裁剪自上游 NinebotDebug：<https://github.com/EVWD1337/NinebotDebug>
- 上述项目与本项目均遵循 MIT 许可证（见 [LICENSE](LICENSE)），版权归原作者所有；本网页版仅做协议移植与界面重写，与九号公司（Ninebot / Segway）无关。

写错固件会让控制器或仪表无法启动，请自备与车型匹配的固件并保持车辆通电。
