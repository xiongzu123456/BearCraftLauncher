# Bear Craft Launcher (BCL)

Minecraft Java 版安卓启动器。基于 FCL 1.3.4.8 内核改造，界面参考 PCL2 风格。

## 特性

- **真实可玩**：内置 JRE 8 / 17 / 21 / 25、LWJGL、GL4ES、MobileGL、virgl、ANGLE，安装后可直接启动原生 Minecraft Java 版，无需额外配置运行环境。
- **完整版本清单**：支持正式版、快照、远古 Beta / Alpha，含 1.4.7、1.5.2 等老版本。
- **模组生态**：Forge / Fabric / NeoForge / Quilt / Legacy Fabric 安装，模组、资源包、光影、整合包导入。
- **陶瓦联机**：内置 terracotta，支持局域网互联与邀请码房间。
- **多账号**：离线登录、微软账号、外置登录（authlib-injector）。
- **PCL 风格界面**：深色渐变背景、蓝色主色 #2E7CF6、像素风图标。

## 安装

1. 下载 `BCL-v3.apk`
2. 允许「安装未知来源应用」
3. 安装后首次启动授予存储权限
4. 进入「下载」页面选择游戏版本并安装，装好后点「启动」

> 包名为 `com.tungsten.fcl`，与官方 FCL 冲突。若设备已安装 FCL，请先卸载再安装 BCL。

## 环境要求

- Android 8.0（API 26）及以上
- arm64-v8a 设备
- 建议 4GB 以上运行内存

## 数据目录

游戏文件位于 `/sdcard/BCL/`（`.minecraft`、`control`、`log`、`share`）。

## 文件校验

| 项目 | 值 |
| --- | --- |
| 文件名 | BCL-v3.apk |
| 大小 | 161 MB |
| 包名 | com.tungsten.fcl |
| 版本 | 1.3.4.8 (versionCode 1348) |
| minSdk | 26 |
| 架构 | arm64-v8a |

## 说明

本项目为界面与品牌定制版本，游戏运行能力来自 FCL 内核。

## 许可

内核部分遵循 FCL 原项目许可（GPL-3.0）。
