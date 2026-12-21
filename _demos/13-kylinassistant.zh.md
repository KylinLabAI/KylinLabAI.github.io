---
layout: demo-article
title: "麒麟助手 KylinAssistant — 让机器按时下班"
date: 2026-12-10
category: development
lang: zh
slug: kylinassistant
permalink: /zh/demos/kylinassistant.html
tags: ["效率工具", "托盘应用", "命令行", "磁盘清理", "本地工具"]
description: "麒麟助手 KylinAssistant：单例常驻的日常辅助工具集，提供平滑关机、先预览后删除的磁盘清理、速记，以及本地 Anthropic 兼容 API 桥接。"
demo_link: "https://gitee.com/KylinLab/KylinAssistant-App"
status: release
logo: /assets/resources/kylinassistant/logo_256.png
---

[English](/demos/kylinassistant.html)

# 麒麟助手 KylinAssistant — 让机器按时下班

![麒麟助手 Logo](/assets/resources/kylinassistant/logo_256.png)

**系统托盘常驻的日常助手，让你和自动化脚本驱动同一个运行实例——点一下，或敲一条命令。**

---

## 问题背景

漫长的构建、渲染、下载与夜间任务，往往比人先“下班”。继续等会耽误时间；直接关机又可能让应用异常退出，下次开机弹出“重新打开全部窗口”。与此同时，临时文件、缓存与旧日志正在悄悄占满磁盘。

现有工具总要二选一：桌面工具在无显示器机器上毫无用处，命令行工具在你只想点托盘图标时又不够友好；而且两者都无法让人与脚本看到同一份状态。

## 解决方案

麒麟助手是一个单文件可执行文件，提供两个入口。人打开托盘窗口；脚本或 AI 智能体使用命令行。两者访问同一个运行实例，因此关机计划或清理预览不会重复，也不会出现状态不一致。

它从日常最需要的任务开始：**平滑定时关机**、**先预览后删除的磁盘清理**、**速记**，以及**可选的本地 LLM API 桥接**——全部以插件式任务组织。

---

## 核心价值

| 你能得到 | 实现方式 |
|---|---|
| 一个文件，两个入口 | Windows / macOS 图形界面；Windows / macOS / Linux 命令行；共享同一实例。 |
| 第二天不再一堆恢复窗口 | 倒计时、随时取消、先请求应用正常关闭，仅强制关闭顽固应用。 |
| 清理过程可核对 | 预览包含路径、类型、大小与存在时长；必须显式确认；保留删除记录。 |
| 随时记录想法 | 全局快捷键打开纯文本速记弹窗；内容留在本机，重启后仍在。 |
| 本地 AI 工具无需第二个运行时 | 默认关闭、仅回环的 Anthropic 兼容桥接，带客户端令牌。 |
| 面向自动化 | 机器可读输出，长任务可即时返回已接受确认。 |
| 无账号、无云、无遥测 | 一切留在本机，不上传任何内容。 |

---

## 功能特性

### 平滑定时关机

按延迟或指定时刻安排，实时倒计时，随时取消。到点时先请求打开的应用正常关闭，再强制关闭顽固应用。正常退出的应用不会在下次开机触发“重新打开全部窗口”。

### 先预览后清理

选择命名规则集，预览每个候选项的大小与存在时长，然后确认要删除的确切内容。浏览器缓存规则默认关闭，每次删除都会记录，便于事后查看。

### 速记

在任意应用中按全局快捷键，输入纯文本并关闭弹窗即可保存，无需点击保存按钮。之后可在速记页面或命令行读取、复制、剪切、重命名或删除。速记只保存在本机，磁盘清理永远不会触及它。

### 可选的本地 LLM API 桥接

启用后，麒麟助手在 `127.0.0.1` 提供 Anthropic Messages 端点。它默认关闭，需要本地客户端令牌，支持命名上游配置与模型映射，也可直通到已兼容 Anthropic 的上游。无需增加第二个进程或运行时。

### 单一运行实例

关闭窗口后助手仍在托盘运行。后续命令行请求会交给同一个实例。在无显示器且没有待处理任务的机器上，助手会自动退出，而不是一直驻留。

---

## 快速开始

1. 从下方发布页下载适合您平台的最新版本。
2. 运行可执行文件。桌面端会先在托盘启动；主窗口只在您主动打开时出现。
3. 从左侧导航栏打开 **平滑关机** 或 **磁盘清理**。
4. 更喜欢终端？用命令行执行相同动作；长任务默认即时返回确认，除非您要求等待结果。

---

## 下载

| 平台 | 下载 | 入口 |
|------|------|------|
| Windows | [最新版本](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest) | 图形界面 + 命令行 |
| macOS | [最新版本](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest) | 图形界面 + 命令行 |
| Linux | [最新版本](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest) | 命令行 |

海外用户可从 [GitHub Releases](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest) 下载。

---

## 隐私

麒麟助手完全在用户自己的机器上运行。没有账号、遥测或分析。关机计划、清理规则、速记、设置与删除记录都保留在本机。可选的 LLM 桥接只绑定回环地址，不会向其他主机暴露监听端口。

---

## 状态

**当前状态：** 已发布

v0.1.4 是正式版本。这是维护版本，没有面向用户的功能变更；上述功能集即为当前发布基线。

---

## 社区

请关注专属发布仓库获取版本动态与下载链接：

- [GitHub Releases](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest)
- [Gitee Releases](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest)
- 联系方式：kylinlab.tech
