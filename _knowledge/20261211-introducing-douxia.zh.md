---
title: DouXia 上手指南：把多平台 AI 对话整理成本地知识库
platform: github-pages
language: zh-CN
date: 2026-12-11T00:00:00.000Z
description: >-
  把各平台 AI 对话收进一个本地知识库：按主题聚类、生成知识图谱与 AI 笔记，再配合自动捕获、备份恢复和 Markdown 导出。本文讲清 DouXia
  解决什么问题、如何上手，以及它不适合谁。
keywords:
  - DouXia
  - AI 对话管理
  - 本地知识库
  - 知识图谱
  - 独立开发者
tags:
  - 独立开发者
  - AI 工具
  - 知识管理
  - 本地优先
  - 效率工具
category: IndieDev
word_count: 0
author: kylinlab.tech
layout: knowledge-article
lang: zh
slug: introducing-douxia
permalink: /zh/knowledge/introducing-douxia.html
published: true
excerpt: >-
  把各平台 AI 对话收进一个本地知识库：按主题聚类、生成知识图谱与 AI 笔记，再配合自动捕获、备份恢复和 Markdown 导出。本文讲清 DouXia
  解决什么问题、如何上手，以及它不适合谁。
image: /assets/img/covers/introducing-douxia.png
toc: true
ghp_canonical_url: 'https://kylinlab.tech/zh/knowledge/introducing-douxia.html'
ghp_series: ''
ghp_disqus_shortname: ''
---

# DouXia 上手指南：把多平台 AI 对话整理成本地知识库

![封面图：一只橙色小青龙坐在书桌前使用笔记本电脑，桌上摆着台灯和咖啡，背景是夜晚的城市窗景](/assets/resources/20261211-introducing-douxia/cover-zh.jpg)

> 一款把聊天记录自动整理成主题、笔记与知识图谱的本地优先工具——从痛点到上手，一次讲清。

## 为什么值得看

你大概也经历过这种事：在豆包、元宝、DeepSeek、ChatGPT、Claude 里聊过不少有价值的内容，几周后想找回其中一条，却只能一个个 App 翻历史记录。对话本身是资产，但散落在各个平台里，就等于没有资产。

DouXia 想解决的就是这件事：把各平台的对话收进一个本地知识库，自动聚类成主题，用 AI 生成笔记和摘要，再给你一张能看懂全貌的知识图谱。这篇讲清楚它解决什么问题、怎么上手，以及它不适合谁。

![DouXia 的绿色豆荚形 Logo，旁边站着一个小机器人](/assets/resources/20261211-introducing-douxia/logo-256.png)

## 你将学到三点

1. 对话只有被结构化之后才真正可用：导入与自动捕获是起点，不是终点。
2. AI 不只是陪你聊天，还能帮你整理自己聊过的内容：主题聚类、知识图谱、AI 笔记、智能清理。
3. 数据留在自己手里才算闭环：本地存储、备份恢复、自由导出与局域网共享，缺一不可。

## 背景与选型思路

问题不在于"聊得少"，而在于"找不到、用不上"。平台自带的历史记录有三个天然短板：只覆盖自己这一家、只能按时间线翻、几乎不能二次加工。于是同样的内容，你在 A 平台问过一次，换到 B 平台又问一次，最后哪里都没留下可复用的东西。

DouXia 的思路是把"对话管理"从聊天工具里剥离出来，单独做一层：先聚合，再结构化，然后交给 AI 做摘要与归类，最后把数据的控制权还给用户。

| 你关心的事 | 只用平台自带历史 | 用 DouXia |
|---|---|---|
| 跨平台找回一条对话 | 每个 App 里各翻各的 | 一个知识库统一检索与筛选 |
| 把对话变成可复用的笔记 | 手动复制粘贴 | AI 生成笔记，导出 Markdown |
| 看清自己都在聊什么 | 只能靠印象 | 主题聚类 + 知识图谱 |
| 清理冗余对话 | 逐条手动删 | AI 给建议，你确认后再删 |
| 数据放在哪里 | 留在平台云端 | 本地存储，可备份与恢复 |

## 方案总览：从采集到掌控的四个环节

整体可以看成一条单向流水线：采集对话 → 结构化整理 → AI 增强 → 本地掌控。每一步都对应一组明确的界面，而不是藏在菜单里的黑盒。

### 准备：先配好 AI 引擎

整理和摘要都依赖模型，所以第一步是把 AI 引擎接上。设置页里填 AI Provider、Base URL 和 API Key，保存前可以点 Test Connection 验证连通性。截图示例里选的是 DeepSeek；API Key 输入框做了遮蔽显示，不用裸露在页面上。

![AI Engine 设置页，可填写 AI Provider、Base URL 与 API Key，并提供 Test Connection 和 Save 按钮](/assets/resources/20261211-introducing-douxia/douxia-settings-ai-config.png)

平台层面是另一组开关：元宝、DeepSeek、豆包、ChatGPT 等各自独立启用或关闭。也就是说，你接了哪些平台、让 DouXia 处理哪些来源，是可以逐个控制的。

![Platform Management 设置页，列出元宝、DeepSeek、豆包、ChatGPT 等平台及其启用状态](/assets/resources/20261211-introducing-douxia/douxia-settings-ai-platform.png)

### 1. 采集：导入与自动捕获

导入页支持按平台切换，豆包、元宝、DeepSeek、ChatGPT 等各有自己的标签页，下面列出已导入的文件和状态。历史对话可以一次性搬进来，不必从零开始积累。

![知识库导入页面，顶部可按豆包、元宝、DeepSeek、ChatGPT 等平台切换，下方列出已导入的文件](/assets/resources/20261211-introducing-douxia/douxia-knowledge-import.png)

更省心的是 Capture Settings 里的 Auto-capture：打开之后，对话完成就自动保存，不需要每次手动点一下。这个开关决定了知识库是"想起来才更新"，还是"一直在悄悄长大"。

![Capture Settings 设置页，Auto-capture 开关可在对话完成后自动保存](/assets/resources/20261211-introducing-douxia/douxia-settings-import-auto.png)

### 2. 整理：从筛选到知识图谱

数据进来之后，先靠筛选和列表把范围收窄，再谈结构。列表页顶部提供筛选条件，下方逐条展示对话及状态，适合带着具体问题去找一条记录。

![知识库列表页，顶部有筛选条件，下方按列展示对话条目及状态](/assets/resources/20261211-introducing-douxia/douxia-knowledge-filter.png)

往上一层是 Topic Clusters：系统按主题把对话聚成簇，每一簇带自己的条目数量。这一步的价值是把"我聊过什么"从一堆标题，变成几个可以命名的方向。

![Topic Clusters 页面，按主题分组列出对话簇及各自条目数量](/assets/resources/20261211-introducing-douxia/douxia-knowledge-topic-clusters.png)

Knowledge Graph 则把同样的结构可视化：每个彩色圆形代表一个主题簇，圆的大小对应内容体量。相比逐条列表，这张图更适合回答"我的注意力到底花在哪儿了"。

![Knowledge Graph 页面，用五个不同颜色的圆形展示按主题聚合的对话簇](/assets/resources/20261211-introducing-douxia/douxia-knowledge-graph.png)

### 3. 增强：AI 笔记、摘要与智能清理

AI 笔记是把一次对话转成结构化文档的入口。截图里的示例标题是"AI Chat App 市场份额与用户活跃度深度解读"，正文自动分成概述、关键知识点等小节，底部可以直接导出 Markdown，也可以删除。它解决的不是"记下来"，而是"记成能再次使用的形态"。

![AI 生成的笔记详情，标题为「AI Chat App 市场份额与用户活跃度深度解读」，包含概述与关键知识点等小节](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-notes.png)

AI Summary 走的是另一条路：保留摘要与要点，让你在几十秒内判断这条对话值不值得展开。对高频使用 AI 的人来说，这比完整回放对话省事得多。

![AI Summary 页面，对一段关于 AI 应用使用统计的对话生成英文摘要与要点](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-summary.png)

Smart Cleanup 是少数把 AI 用在"减法"上的功能：它逐条列出建议清理的对话和原因，由你确认后再执行。这里的关键设计是"建议而非自动删除"——判断权留给人，AI 只负责把候选摆出来。

![Smart Cleanup 页面，AI 逐条列出建议清理的对话与原因，右上角可一键运行](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-recommend-delete.png)

真正确认时还有一道明确的删除弹窗，Cancel 与 Delete 分列两侧。这类二次确认看着普通，却是本地知识库该有的克制。

![删除确认弹窗，显示 Confirm Delete 提示与 Cancel、Delete 按钮](/assets/resources/20261211-introducing-douxia/douxia-knowledge-delete.png)

### 4. 掌控：数据、导出与共享

Data Management 里能看到存储位置、库内条目统计，以及 Backup Database 与 Restore Database 两个按钮。换个机器、升级版本或者误操作之前，先备份，这是本地优先工具的基本纪律。

![Data Management 设置页，显示本地存储路径，并提供备份与恢复数据库按钮](/assets/resources/20261211-introducing-douxia/douxia-settings-data-folder.png)

Export Settings 允许指定默认导出目录，导出时直接落到这个文件夹，不再每次弹窗询问。把笔记导出成 Markdown 之后，它就不再依赖 DouXia 本身——这点很重要，知识库最怕的是数据 locked in。

![Export Settings 设置页，可指定默认导出目录，支持选择文件夹或清除](/assets/resources/20261211-introducing-douxia/douxia-settings-file-export-folder.png)

LAN Sharing 是一个开关式的局域网共享：需要跨设备访问时打开，不需要时关掉。它比把数据传到公网服务上更可控，也更符合这类工具的定位。

![LAN Sharing 设置页，用一个开关控制局域网共享的开启与关闭](/assets/resources/20261211-introducing-douxia/douxia-settings-lan-share.png)

最后是 Language：中文与 English 可随时切换。界面语言能切，意味着这套工具并不局限于中文语境。

![Language 设置页，可在中文与 English 之间切换界面语言](/assets/resources/20261211-introducing-douxia/douxia-settings-language.png)

About 页显示应用名为 DouXia、版本 v1.0.0，版权归 KylinLab.tech。整体来看，它更像一个把"对话资产管理"做成日常工具的独立项目，而不是某个大产品的附属功能。

![DouXia 的 About 页面，显示应用名、版本 v1.0.0 与版权信息](/assets/resources/20261211-introducing-douxia/douxia-about.png)

## 效果与收益

把上面几步连起来看，DouXia 带来的其实不是某一个惊艳功能，而是一整套习惯的改变：

- 找东西的方式变了：从"记得在哪个 App 里问过"变成"在一个库里筛选和搜索"。
- 对话的寿命变长了：一次问答可以被提炼成笔记、摘要，再导出到自己的笔记系统里长期使用。
- 清理有了依据：Smart Cleanup 给出候选和理由，你决定删不删，而不是凭感觉批量清空。
- 数据结构是可见的：主题簇和知识图谱让"我到底在关心什么"变成一个能回答的问题。
- 退出成本可控：本地存储、备份恢复、Markdown 导出，三样凑齐才敢把长期数据放进去。

## 适用边界

这篇只聊 DouXia 是什么、怎么用、适合谁；不展开它的实现架构，也不做与其他知识管理工具的逐项跑分。

它更适合那些高频使用多个 AI 应用、又确实想沉淀内容的人。如果你只在单一平台偶尔聊几句，平台自带的历史记录大概就够用，引入一套独立知识库反而增加了维护成本。另外，AI 摘要与主题聚类依赖你配置的模型，效果会因模型选择和原始对话质量而异——这部分建议自己在小样本上先试。

## 项目地址

DouXia 由 KylinLab.tech 开发，项目地址：https://gitee.com/KylinLab/DouXia

## 总结（3 条）

1. 先聚合再结构化：跨平台的对话只有收进一个可检索的库，才从"聊过"变成"拥有"。
2. AI 用在整理上，比用在生成上更值：笔记、摘要、聚类、清理建议，都是在减少你之后的时间开销。
3. 数据的可退出性决定长期信任：本地存储、备份恢复与 Markdown 导出，是这类工具值得托付的前提。
