# 龙之光 DL · DragonLightModel

本仓库是「龙之光 DL」桌面端与安卓端的**公开信息仓库**，仅存放面向客户端下发的公开数据，不包含任何模型源代码、训练脚本、明文权重或密钥。

## 仓库内容

| 文件 | 用途 |
| --- | --- |
| `announcement.json` | 客户端启动时拉取的最新公告 |
| `CHANGELOG.md` | 版本更新日志 |
| `models/index.json` | 模型选择器使用的远程模型索引（名称、SHA-256、大小、下载来源） |

## 模型与安装包分发

- 模型二进制以加密容器 `.dlm`（DLM2 双层加密）形式分发；
- 桌面端 EXE 与安卓 APK 作为 Release 附件分发；
- 均通过 [Releases](https://github.com/AnsuDelastre/DragonLightModel/releases) 提供，不进入本仓库源码树。

## 许可与声明

模型源代码为闭源，**本作者保留所有权利（All rights reserved by the author）**。
当前公开测试版本：`0.0.1-beta`。