---
title: >-
  DouXia - Turn Scattered AI Conversations into a Searchable Local Knowledge
  Base
platform: github-pages
language: en-US
date: 2026-12-11T00:00:00.000Z
description: >-
  DouXia pulls scattered AI conversations into one local, searchable knowledge
  base — topic clusters, a knowledge graph, AI notes and summaries, plus backup,
  Markdown export and LAN sharing. Here is what it solves, how to start, and who
  it is not for.
keywords:
  - DouXia
  - AI conversation management
  - local knowledge base
  - knowledge graph
  - indie developer
tags:
  - IndieDev
  - AI Tools
  - Knowledge Management
  - Local First
  - Productivity
category: IndieDev
word_count: 0
author: kylinlab.tech
layout: knowledge-article
lang: en
slug: introducing-douxia
permalink: /knowledge/introducing-douxia.html
published: true
excerpt: >-
  DouXia pulls scattered AI conversations into one local, searchable knowledge
  base — topic clusters, a knowledge graph, AI notes and summaries, plus backup,
  Markdown export and LAN sharing. Here is what it solves, how to start, and who
  it is not for.
image: /assets/img/covers/introducing-douxia.png
toc: true
ghp_canonical_url: 'https://kylinlab.tech/knowledge/introducing-douxia.html'
ghp_series: ''
ghp_disqus_shortname: ''
---

# DouXia - Turn Scattered AI Conversations into a Searchable Local Knowledge Base

![Cover image: A small orange dragon working on a laptop at a desk with a desk lamp and coffee, against a night city view](/assets/resources/20261211-introducing-douxia/cover-en.jpg)

> A local-first tool that turns chat logs into topics, notes and a knowledge graph — from pain point to first run, in one guide.

## Why This Matters

You've probably done this too: you had genuinely useful conversations in Doubao, Yuanbao, DeepSeek, ChatGPT and Claude, and weeks later you want to find one specific reply — so you dig through each app's history one by one. Conversations are assets, but scattered across platforms, they might as well not exist.

That is the problem DouXia set out to solve: pull conversations from different platforms into one local knowledge base, cluster them into topics automatically, use AI to generate notes and summaries, and give you a knowledge graph that makes the whole picture legible. This article explains what it solves, how to get started, and who it is not for.

![DouXia's green pod-shaped logo with a small robot standing beside it](/assets/resources/20261211-introducing-douxia/logo-256.png)

## What You'll Learn

1. Conversations only become truly useful once they are structured: importing and auto-capture are the starting line, not the finish line.
2. AI is not just for chatting with you — it can help you organise what you already talked about: topic clustering, a knowledge graph, AI notes, and smart cleanup.
3. Data is only a closed loop when it stays in your hands: local storage, backup and restore, free export and LAN sharing — none of these is optional.

## Background and Why This Approach

The problem isn't "chatting too little" — it's "can't find it, can't use it." Platform-native histories have three inherent weaknesses: they only cover their own platform, they can only be browsed chronologically, and they barely support any second-pass processing. So the same content gets asked once on platform A and again on platform B, and in the end nothing reusable is left anywhere.

DouXia's idea is to peel "conversation management" out of the chat tool and make it a separate layer: aggregate first, then structure, then hand it to AI for summarising and classification, and finally return control of the data to the user.

| What you care about | Platform history only | With DouXia |
|---|---|---|
| Find one cross-platform conversation | Dig through each app separately | One knowledge base, unified search and filters |
| Turn a conversation into a reusable note | Manual copy and paste | AI-generated notes, export to Markdown |
| See what you've actually been talking about | Guesswork | Topic clusters + knowledge graph |
| Clean out redundant conversations | Delete one by one | AI suggests, you confirm, then delete |
| Where the data lives | Platform cloud | Local storage, backup and restore available |

## Solution Overview: Four Stages from Capture to Control

Think of it as a one-way pipeline: capture conversations → structure and organise → AI enhancement → local control. Each stage maps to a concrete set of screens rather than a black box buried in a menu.

### Prep: Connect an AI Engine First

Both organising and summarising depend on a model, so the first step is connecting the AI engine. On the settings page you fill in the AI Provider, Base URL and API Key, and you can click Test Connection to verify connectivity before saving. The screenshot example uses DeepSeek; the API Key field is masked so it isn't exposed on the page.

![AI Engine settings page with AI Provider, Base URL and API Key fields plus Test Connection and Save buttons](/assets/resources/20261211-introducing-douxia/douxia-settings-ai-config.png)

Platforms are a separate set of switches: Yuanbao, DeepSeek, Doubao, ChatGPT and others can each be enabled or disabled independently. In other words, which platforms you connect and which sources DouXia processes are under your per-source control.

![Platform Management settings page listing Yuanbao, DeepSeek, Doubao and ChatGPT with their enabled states](/assets/resources/20261211-introducing-douxia/douxia-settings-ai-platform.png)

### 1. Capture: Import and Auto-Capture

The import page switches by platform — Doubao, Yuanbao, DeepSeek, ChatGPT and others each have their own tab, with imported files and their status listed below. You can move your history in one go instead of starting from zero.

![Knowledge base import page with platform tabs for Doubao, Yuanbao, DeepSeek and ChatGPT and a list of imported files](/assets/resources/20261211-introducing-douxia/douxia-knowledge-import.png)

The bigger time-saver is Auto-capture in Capture Settings: switch it on and the conversation is saved automatically once it finishes — no manual click each time. This switch decides whether your knowledge base only grows "when you remember" or is quietly growing all the time.

![Capture Settings page where the Auto-capture switch saves conversations automatically after completion](/assets/resources/20261211-introducing-douxia/douxia-settings-import-auto.png)

### 2. Organise: From Filters to the Knowledge Graph

Once data is in, narrow the scope with filters and the list before talking about structure. The list page has filter controls at the top and shows each conversation with its status below — ideal when you are hunting for one specific record.

![Knowledge base list page with filters at the top and conversation entries with statuses in columns below](/assets/resources/20261211-introducing-douxia/douxia-knowledge-filter.png)

One level up is Topic Clusters: the system groups conversations by topic, and each cluster carries its own item count. The value here is turning "what have I talked about" from a pile of titles into a handful of nameable directions.

![Topic Clusters page listing conversation clusters grouped by topic with their item counts](/assets/resources/20261211-introducing-douxia/douxia-knowledge-topic-clusters.png)

The Knowledge Graph visualises the same structure: each coloured circle represents a topic cluster, and the circle's size maps to its content volume. Compared with a row-by-row list, this graph is better at answering "where did my attention actually go?"

![Knowledge Graph page showing five differently coloured circles for topic-clustered conversations](/assets/resources/20261211-introducing-douxia/douxia-knowledge-graph.png)

### 3. Enhance: AI Notes, Summaries and Smart Cleanup

AI notes are the entry point for turning one conversation into a structured document. The example in the screenshot is titled "AI Chat App Market Share and User Activity: An In-Depth Analysis"; the body is automatically split into sections such as overview and key takeaways, with Markdown export and delete available at the bottom. What it solves is not "writing it down" but "writing it down in a form you can use again."

![AI-generated note detail titled AI Chat App Market Share and User Activity with overview and key-takeaway sections](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-notes.png)

AI Summary takes a different route: it keeps the summary and key points so you can decide in tens of seconds whether a conversation is worth opening in full. For anyone who uses AI heavily, that's far less work than replaying the whole conversation.

![AI Summary page generating an English summary and key points for a conversation about AI app usage statistics](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-summary.png)

Smart Cleanup is one of the few features that uses AI for subtraction: it lists conversations suggested for cleanup one by one with the reasons, and executes only after you confirm. The key design choice is "suggest, don't auto-delete" — judgement stays with the human, and AI just lays out the candidates.

![Smart Cleanup page where AI lists suggested conversations and reasons one by one with a run button at the top right](/assets/resources/20261211-introducing-douxia/douxia-knowledge-ai-recommend-delete.png)

There is also an explicit delete dialog at confirmation time, with Cancel and Delete on opposite sides. This kind of second confirmation looks ordinary, but it is the restraint a local knowledge base should have.

![Delete confirmation dialog showing a Confirm Delete prompt with Cancel and Delete buttons](/assets/resources/20261211-introducing-douxia/douxia-knowledge-delete.png)

### 4. Control: Data, Export and Sharing

Data Management shows the storage location, item statistics for the base, and two buttons — Backup Database and Restore Database. Before switching machines, upgrading, or making a mistake you can't undo, back up first: that's basic discipline for a local-first tool.

![Data Management settings page showing the local storage path with database backup and restore buttons](/assets/resources/20261211-introducing-douxia/douxia-settings-data-folder.png)

Export Settings lets you set a default export directory, so exports land straight in that folder instead of prompting you every time. Once a note is exported to Markdown it no longer depends on DouXia itself — and that matters, because the last thing you want from a knowledge base is data locked in.

![Export Settings page where a default export directory can be chosen or cleared](/assets/resources/20261211-introducing-douxia/douxia-settings-file-export-folder.png)

LAN Sharing is a switch-based local network share: turn it on when you need cross-device access, off when you don't. It is more controllable than uploading data to a public service, and a better fit for this kind of tool.

![LAN Sharing settings page with a single switch controlling local network sharing on and off](/assets/resources/20261211-introducing-douxia/douxia-settings-lan-share.png)

Last is Language: Chinese and English can be switched at any time. An interface that can switch languages means the tool isn't confined to a Chinese-speaking context.

![Language settings page where the interface language can be switched between Chinese and English](/assets/resources/20261211-introducing-douxia/douxia-settings-language.png)

The About page shows the app name DouXia, version v1.0.0, and copyright KylinLab.tech. Taken together, it looks more like an independent project that turns "conversation asset management" into an everyday tool than an add-on feature of some bigger product.

![DouXia's About page showing the app name, version v1.0.0 and copyright information](/assets/resources/20261211-introducing-douxia/douxia-about.png)

## Results and Benefits

Put those steps together and what DouXia delivers isn't one dazzling feature — it's a change in a whole set of habits:

- The way you find things changes: from "remembering which app I asked in" to "filtering and searching in one base."
- Conversations live longer: a single Q&A can be distilled into a note or summary and exported to your own note system for long-term use.
- Cleanup has a basis: Smart Cleanup gives candidates and reasons, you decide whether to delete, instead of clearing in bulk on a hunch.
- The data's structure is visible: topic clusters and the knowledge graph turn "what am I actually concerned about" into a question you can answer.
- Exit cost is controllable: local storage, backup and restore, and Markdown export — all three are needed before you dare put long-term data in.

## Where It Doesn't Fit

This article only covers what DouXia is, how to use it and who it suits; it doesn't unpack its implementation architecture or do a feature-by-feature comparison with other knowledge-management tools.

It fits people who use multiple AI apps heavily and genuinely want to retain what they create there. If you only chat occasionally on a single platform, the platform's own history is probably enough, and adding a separate knowledge base just adds maintenance overhead. Also, AI summaries and topic clustering depend on the model you configure — results vary with model choice and the quality of the original conversations, so try it on a small sample first.

## Project Page

DouXia is built by KylinLab.tech — project page: https://gitee.com/KylinLab/DouXia

## Three Takeaways

1. Aggregate first, then structure: conversations only go from "talked about" to "owned" once they are collected into one searchable base.
2. AI is more valuable at organising than at generating: notes, summaries, clusters and cleanup suggestions all reduce the time you spend later.
3. Data exitability determines long-term trust: local storage, backup and restore, and Markdown export are the prerequisites for entrusting a tool with your data.
