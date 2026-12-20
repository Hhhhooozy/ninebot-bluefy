# Ninebot Debug · iOS 网页移植版（Bluefy）

> 本仓库只是 **EVWD1337/NinebotDebug** 的 iOS 网页移植版，**不是原作者发布的 iOS 版本**。
> 原始工程：<https://github.com/EVWD1337/NinebotDebug>（Android / Java 应用，MIT 许可）。
> 原作者：**EVWD1337** 及该仓库的贡献者。本仓库仅做协议与界面的 Web Bluetooth 等价实现，供个人自用。

**在线使用（iPhone 用 Bluefy 打开）：<https://hhhhooozy.github.io/ninebot-bluefy/>**

## 归属（共创署名）

| 角色 | 署名 |
| --- | --- |
| 原作者 / 原始 Android 工程 | **EVWD1337** — <https://github.com/EVWD1337/NinebotDebug> |
| 本 iOS 网页移植版 | **Hhhhooozy** — 本仓库 `index.html` |
| 许可 | MIT（沿用原始项目） |

本仓库的加密协议、指令格式、寄存器定义、固件白名单与界面文案，全部来自原作者的 Android 工程；移植版只把它们改写为可在 iPhone 浏览器中运行的 Web Bluetooth 实现，原作者及原仓库贡献者的著作权与署名权完整保留。若原作者希望本仓库改名、下线或合并回主仓库，请开 Issue 说明。

---

## 这是什么

九号（Ninebot）电动车调试工具 **Ninebot Debug** 的网页移植版：把原 Android 工程（包名 `com.reawork.tftpatcher`，应用名 Ninebot Debug 2.9.1）的蓝牙加密握手、固件刷写与寄存器操作，用 Web Bluetooth 在 iPhone 的 **Bluefy** 浏览器里等价实现。

- 形态：**单文件网页**（`index.html`，无后端、无依赖、不上传任何车辆数据）
- 运行环境：**iPhone + Bluefy（Web BLE Browser）**，或桌面 Chrome / Edge
- 原 Android 版：无法在 iPhone 使用，因此有本移植版

## 和原版的关系

| | 原 Android 版 | 本移植版 |
| --- | --- | --- |
| 仓库 | EVWD1337/NinebotDebug | 本仓库（`index.html`） |
| 语言 | Java | 原生 JS（无框架） |
| 蓝牙 | Android BLE API | Web Bluetooth API |
| 加密 | Encryption2 / AES-128 / TEA | 同算法纯 JS 实现 |
| 固件 | 内置 assets | 运行时从原始仓库下载 + SHA-256 校验 |
| 许可 | MIT | MIT（沿用） |

已实现：DIS 控制器刷写（IAP BEGIN/WRITE/CRC/RESET）、TFT 仪表刷写、原厂恢复、解速固件、MZ3 可控速度、F2z 救砖、TFT 彩蛋/菜单、灯效 F1、P 档呼吸灯 F0、油门爆闪 F2/F3、功率诊断 F4、功率峰值 F5、显示修复 F7、MZ3 `0xFE` 切换、手柄灯条 RGB、TFT Wi-Fi 信息读取、本机配对密钥保存。

## 使用说明

**1. 环境准备**

- iPhone 安装 **Bluefy（Web BLE Browser）**；Safari 不支持 Web Bluetooth，不要用 Safari 打开。
- 用本页的 **https 地址**打开（Web Bluetooth 只在安全上下文可用，`file://` 不行）：
  <https://hhhhooozy.github.io/ninebot-bluefy/>
- 车辆通电、仪表点亮；**把九号官方 App 从后台彻底退出**，避免抢占蓝牙通道。
- 手机开启蓝牙，给 Bluefy 蓝牙权限。

**2. 连接车辆**

点「连接车辆」→ 在系统弹窗里选择你的车（广播名一般是车辆序列号）→ 连接成功后页面显示车型与固件版本。

**3. 首次配对（Encryption2）**

按页面提示，在限定时间内按车辆按键确认。握手成功后密钥保存在本机浏览器；之后可直接「密钥登录」，不必再按键。也支持手动填入已有密钥。

**4. 刷写固件**

1. 在「车辆」页选对**车型方案**（决定固件白名单与寄存器功能可用性）；
2. 到「固件」页点对应按钮，页面会先下载固件并做 **SHA-256 校验**，校验不通过不会写入；
3. 刷写期间保持页面在前台、不要锁屏、不要切后台、不要断开蓝牙；
4. 完成后车辆会重启，等仪表重新点亮再继续。

**5. 诊断与灯效**

灯效 / 呼吸灯 / 油门爆闪 / 功率诊断 / 功率峰值 / 显示修复 / MZ3 速度显示切换等寄存器操作，**需要先刷入支持对应功能的固件**才会响应。

**6. 设置页**

- 固件源：默认依次尝试 jsDelivr、GitHub raw、fastly 三个镜像，也可自己填地址；
- 超长帧自动分包、DIS 224B 高速包开关；
- 本机配对密钥的保存 / 删除；
- 固件白名单外的本地 `.bin` 文件刷写（不校验 SHA-256，风险自负）。

## iOS 上的已知限制

- **TFT Wi-Fi 高速刷写未移植**：原版是手机连车机热点后请求 `http://192.168.1.1`，https 页面发明文请求会被浏览器按混合内容拦截。页面保留 Wi-Fi 信息读取，刷写统一走蓝牙。
- **DIS 224B 高速包需要 MTU ≥ 240**：Web Bluetooth 无法协商 MTU，iOS 通常 185，所以做成设置里的开关且默认关闭。
- **配对密钥按车辆 SN 存 localStorage（明文）**，不是 Android Keystore 级别。

## 免责声明

刷写固件会改写车辆控制器与仪表固件，可能导致车辆无法启动、功能异常、失去保修，甚至造车人身伤害或违反当地上路法规。**所有操作由使用者自行判断并承担全部后果**，请仅在私人场地、车辆停稳、电量充足时操作。本页面不上传任何车辆数据。

## 许可

沿用原始项目 **MIT** 许可。原始代码与固件版权归 **EVWD1337/NinebotDebug** 及其贡献者所有；本仓库仅包含网页移植实现。
