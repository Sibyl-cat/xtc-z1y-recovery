# 小天才电话手表 Z1y（SC9820E）救砖工具包与使用指南

本仓库提供针对**小天才电话手表 Z1y（主板代号 `sp9820e_xtc`，紫光展锐 SC9820E）**在陷入原厂 Recovery 自动升级死循环后的故障说明、免拆机救砖/降级工具及日常低内存维护指南。

> [!WARNING]
> **刷机须知**
> 1. 本工具与固件仅适用于 **展讯 SC9820E（`sp9820e_xtc`）平台的 Z1 / Z1y**。
> 2. 全量线刷会清空手表内的用户数据（`UserData`），刷写过程中请勿断开磁吸充电线或让手表断电。
> 3. 刷写过程会自动备份并回写本机 `ProdNV` / `NV_WLTE`（IMEI、Wi-Fi/蓝牙 MAC 与射频校准不会丢失）。

---

## 一、设备硬件与系统基线

- **机型 / 主板代号**：小天才电话手表 Z1y（`sp9820e_xtc`）
- **SoC / 架构**：紫光展锐（展讯）SC9820E，32 位 ARMv7-A（`armeabi-v7a`）
- **系统版本**：Android 4.4.4 KitKat（API 19，`KTU84P`）
- **存储架构**：**NAND Flash + UBI / UBIFS**（非 eMMC + ext4）
- **内存与屏幕**：内核可用物理内存约 **173 MB**（`177,180 kB`，启用 `low-ram` 模式 + 200 MB ZRAM）；屏幕分辨率 `240×240`

---

## 二、故障情况说明

### 1. 故障现象
- 手表每次开机都被 Bootloader 读取到 `misc` 分区（或 `/cache/recovery/command`）中的升级标志位，直接拉起原厂 `/sbin/recovery`，无法进入正常桌面。
- Recovery 自动运行 `/tmp/update_binary` 安装 OTA 增量包时，对 `/system` 分区执行完整性校验失败并退出；但升级标志位未被清除，手表重启后反复循环直至电池耗尽。
- 虽然重启间隙 ADB 短暂连通（`VID_1782&PID_5D06`），但仅具备普通 `shell`（`uid=2000`）权限，无法直接清除升级指令或修复 `/system`。

### 2. 故障原因
- 向 `/system` 分区写入非原厂文件（例如安装 `su`、`supolicy`、`libsupol.so` 等）且没有原厂备份机制，破坏了原厂 `/system` UBIFS 卷的完整性基线；
- 一旦手表后续触发 OTA 增量升级，Recovery 对 `/system` 校验必败并锁死在升级循环中。

---

## 三、仓库目录说明

```text
.
├── README.md                                   # 情况说明与使用指南
├── Z1y_Recovery_Tool/                          # 免安装展讯线刷工具
│   ├── CmdDloader.exe                          # 命令行线刷工具（推荐）
│   ├── ResearchDownload.exe                    # 展讯图形化线刷工具
│   └── data/
│       └── sp9820e_xtc_native_user.pac         # 原厂完整固件包（请从 Releases 下载放入此处）
├── SPD_Driver_R4.24.2705/                      # 展讯官方二合一驱动（下载串口 + ADB）
└── ADB_Tools/                                  # 精简版 ADB / Fastboot 工具
```

> **固件放置说明**：原厂线刷包 `sp9820e_xtc_native_user.pac`（约 353 MB，2019-12-30 原厂底包，兼容 `b128k_p2k` 与 `b256k_p4k` 两种 NAND 闪存规格）因超过 GitHub 单文件 100 MB 限制，请从本仓库 [Releases](https://github.com/Sibyl-cat/xtc-z1y-recovery/releases) 下载后放入 `Z1y_Recovery_Tool/data/` 目录。

---

## 四、免拆机救砖与降级步骤

### 1. 安装展讯驱动
打开 [`SPD_Driver_R4.24.2705/`](SPD_Driver_R4.24.2705/)，以管理员身份运行 `DriverSetup.exe`（或按系统位数运行 `DPInst64.exe` / `DPInst32.exe`），安装展讯下载端口与 ADB 驱动。

### 2. 进入展讯下载模式
确保手表有一定电量（若死循环耗尽电，先充电 5 分钟）。

- **方式 A：ADB 一键免拆机进入（推荐）**
  若手表可正常开机但未开启调试，先在手表拨号盘输入 `*#0769651#*` 打开 ADB 开关；在手表正常开机或 Recovery 重启间隙 ADB 在线时，执行：
  ```powershell
  .\ADB_Tools\adb.exe reboot edl
  ```
  > 该机型的展讯 U-Boot 保留了 `edl-download` 重启分支，执行后手表会免拆机直接停留在下载模式。

- **方式 B：断电按键进入（无法连接 ADB 时）**
  先打开 `ResearchDownload.exe` 点击“开始”进入等待状态，再将彻底断电的手表**按住侧键不放**并吸附 USB 线连接电脑。

进入下载模式后，Windows 设备管理器“端口（COM 和 LPT）”中会出现：
- **`SPRD U2S Diag (COMx)`**（硬件 ID：`USB\VID_1782&PID_4D00`），记下端口号 `x`（例如 `COM11`）。

### 3. 全量线刷原厂固件
以管理员身份打开 PowerShell，进入 `Z1y_Recovery_Tool` 目录运行（将 `11` 替换为实际 COM 端口号）：

```powershell
cd Z1y_Recovery_Tool
.\CmdDloader.exe -pac data\sp9820e_xtc_native_user.pac -port 11
```

工具会自动完成 `FDL1`/`FDL2` 加载 → 原机 NV 自动备份与回写 → 全部分区刷写并清除 `misc` 升级标志位 → 自动重启。全程约 **60 秒**，终端输出 **`DownLoad Passed`** 即完成。

### 4. 开机验证
手表自动重启后，USB 设备会从 Recovery 模式（`PID_5D06`）恢复为正常系统模式（`PID_5D24`）。运行以下命令确认已正常启动并降级：

```powershell
.\ADB_Tools\adb.exe shell "getprop sys.boot_completed; getprop ro.product.model; getprop ro.build.version.release; getprop ro.build.date"
```

正常输出应为：
- `sys.boot_completed`: `1`
- `ro.product.model`: `XTC Z1y`
- `ro.build.version.release`: `4.4.4`
- `ro.build.date`: `2019年 12月 30日`

---

## 五、手表后续维护与优化经验

### 1. 避免再次变砖的两条底线
- **不要直接修改 `/system` 分区**：保持 `/system` 原厂只读状态，否则后续触发 OTA 校验仍会卡死在 Recovery 循环。
- **不要用常规工具直接重打包 `.pac` 里的 `system` 镜像**：原厂 `system_b128k_p2k.img` / `system_b256k_p4k.img` 虽主体为 UBIFS，但每个 LEB 首节点的前 16 字节做了专有封装/校验，用常规 `mkfs.ubifs` 重打包刷入会无法挂载开机。
- **防自动升级**：在手表设置或手机家长端关闭自动更新，或在家庭路由器屏蔽小天才 OTA 更新域名。

### 2. 低内存（173 MB RAM）维护与进程说明
- 日常卡顿时，可直接清理后台缓存释放内存：
  ```powershell
  .\ADB_Tools\adb.exe shell am kill-all
  ```
- **系统进程边界参考**：
  - **必须保留**：`com.xtc.systemagent`（底层电源/唤醒代理）、`com.xtc.setting`（设置与网络/蓝牙）、`com.xtc.xtcdialer`（通话拨号）、`com.xtc.message`（短信，按需启动平时不占内存）以及可用的默认桌面。
  - **非核心组件**：`com.xtc.systemupdate_i11`（系统 OTA）、`com.xtc.appupdate`（应用更新）、`com.xtc.weichat`（微聊）、`com.xtc.bleaddfriend`（蓝牙碰一碰）、`com.xtc.grade`（等级）、`com.xtc.motion`（计步）、`com.xtc.selftest`（自检）。
  - 停用上述非核心组件后，开机可用内存（`Free RAM`）可保持在 **~85 MB 以上**（总可用物理内存的一半），ZRAM 物理占用降至 ~10.5 MB；剩余内存中原厂桌面 `com.xtc.i3launcher` 及 `:push` 子进程合计占用约 78.7 MB RSS。

### 3. `240×240` 小方屏操控与软件选型
- **临时调整显示比例**（解决按钮被小屏遮挡）：
  ```powershell
  .\ADB_Tools\adb.exe shell wm density 120    # 缩小界面比例
  .\ADB_Tools\adb.exe shell wm density reset  # 恢复出厂默认比例
  ```
- **零触控辅助操作**（边缘触控难滑动时）：
  ```powershell
  .\ADB_Tools\adb.exe shell input keyevent 22 # 方向右（21=左, 19=上, 20=下, 66=确认, 4=返回, 3=Home）
  .\ADB_Tools\adb.exe shell input swipe 200 120 40 120 200
  ```
- **第三方应用与轻量桌面选型要求**：
  1. 兼容 **Android 4.4（`minSdkVersion <= 19`）**；
  2. 架构为 **32 位 `armeabi-v7a`** 或 **`universal`**（勿选 `arm64-v8a`）；
  3. 避开依赖 `com.google.android.wearable` 共享库的纯 Wear OS 包（否则会报 `INSTALL_FAILED_MISSING_SHARED_LIBRARY`）。
  - 适配参考（均选 API 19 历史兼容版）：KISS Launcher（v3.17 及更早版本）、Tiny Launcher、Wear Mini Launcher / Bubble Cloud 独立旧版、Nova 3.3 / Apex 3.1、MT 管理器 2.x 怀旧版、KOReader、Via 浏览器旧版、Termux `0.79`。
  - 替换桌面时，**必须先验证新桌面能稳定回到主屏并正常打开设置、拨号、短信**，再考虑停用原厂桌面 `com.xtc.i3launcher`。
