# RootLab-KernelSU-API37-avd

预配置好的 Android 模拟器 AVD 镜像（用于 Root 实验环境）。

- 设备名：RootLab-KernelSU-API37
- 系统：Android 17.0 "CinnamonBun"（API 37），x86_64
- Root 方案：KernelSU（LKM 模式，内核层 `su` 可用；镜像为干净系统，未预装管理器 App）
- 分辨率：1080x2400 (420dpi)

## 导入方法

1. 下载 Release 中的 `RootLab-KernelSU-API37-avd.zip` 并解压。
2. 将解压出的 `RootLab-KernelSU-API37.avd` 目录和 `RootLab-KernelSU-API37.ini` 放入你的 AVD 目录：
   - Windows：`%USERPROFILE%\.android\avd\`（若设置了 `ANDROID_AVD_HOME` 则放到对应目录）
3. 编辑 `RootLab-KernelSU-API37.ini`，确保 `path=` 指向 `.avd` 目录的实际绝对路径。
4. 在 Android Studio → Device Manager 中即可看到该设备并启动。

> ⚠️ **导入提示**：`RootLab-KernelSU-API37.ini` 中的 `path=` 记录的是打包时的绝对路径（`D:\Android\avd\...`），
> 与你本机环境必然不一致。导入后如果 Device Manager 不显示该设备或启动报错，请先检查并修正 `.ini` 中的 `path=`
> 和 `path.rel=`，使其指向 `.avd` 目录在你本机的实际位置，再重新打开 Device Manager。

## 说明

- 镜像为**干净系统**（已移除实验应用与第三方输入法），首次启动即为初始状态。
- 需要配合支持 API 37 的模拟器版本（`android-37-ksu-x86_64` 系统镜像）。
- 请勿用于生产用途，仅限安全研究 / 兼容性实验。
