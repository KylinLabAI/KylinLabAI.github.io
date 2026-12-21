---
layout: demo-article
title: "KylinAssistant — Your Machine, Off the Clock"
date: 2026-12-10
category: development
lang: en
slug: kylinassistant
permalink: /demos/kylinassistant.html
tags: ["productivity", "tray-app", "cli", "disk-cleanup", "local-tools"]
description: "KylinAssistant is a tray-resident single-instance assistant for smooth shutdown, preview-first disk cleanup, quick notes, and a local Anthropic-compatible API bridge."
demo_link: "https://github.com/KylinLabAI/KylinAssistant-App"
status: release
logo: /assets/resources/kylinassistant/logo_256.png
---

[中文介绍](/zh/demos/kylinassistant.html)

# KylinAssistant — Your Machine, Off the Clock

![KylinAssistant Logo](/assets/resources/kylinassistant/logo_256.png)

**A tray-resident daily assistant that lets you and your automation drive the same running tool — by a click or by a command.**

---

## Problem

Long builds, renders, downloads, and overnight jobs outlive the person who started them. Waiting delays the end of the day; an abrupt shutdown risks applications exiting badly, so the next start offers to reopen everything. Meanwhile temporary files, caches, and old logs quietly fill the disk.

Existing utilities force a choice: desktop-only tools are useless on a headless machine, command-line-only tools are unfriendly when you just want a tray icon, and neither gives a person and a script the same state.

## Solution

KylinAssistant is one self-contained executable with two doors. A person opens the tray window; a script or AI agent uses the command line. Both talk to the same running instance, so a scheduled shutdown or a cleanup preview is never duplicated or out of sync.

The tool starts with the jobs that matter day to day: **smooth scheduled shutdown**, **safe disk cleanup**, **quick notes**, and an **optional local LLM API bridge** — all organized as plug-in style tasks.

---

## Core Value

| What you get | How it works |
|---|---|
| One file, two doors | GUI on Windows and macOS; CLI on Windows, macOS, and Linux; one shared instance. |
| Shutdown without the morning mess | Countdown, instant cancel, graceful app exit first, force-close only stubborn survivors. |
| Cleanup you can trust | Full candidate preview with path, type, size, and age; explicit confirmation; removal log. |
| Capture a thought anywhere | Global shortcut opens a small plain-text note popup; notes stay local and survive restarts. |
| Local AI tooling without a second runtime | Default-off, loopback-only Anthropic-compatible bridge with client tokens. |
| Automation-friendly | Machine-readable output and instant acknowledgement for long jobs. |
| No account, no cloud, no telemetry | Everything stays on the machine; nothing is uploaded. |

---

## Features

### Smooth Scheduled Shutdown

Schedule by delay or clock time, watch the live countdown, and cancel at any moment. When the time arrives, open applications are asked to close properly before stubborn ones are force-closed. Normal apps do not come back with "reopen everything?" prompts.

### Preview-First Disk Cleanup

Choose named rule sets, preview every candidate with size and age, then confirm exactly what to delete. The browser-cache rule is off by default, and every removal is recorded for review.

### Quick Notes

Press the global shortcut from any application, type plain text, and close the popup. The note is kept without a save step. Read, copy, cut, rename, or delete it later from the Notes tab or the CLI. Notes remain local and are never touched by cleanup.

### Optional Local LLM API Bridge

When enabled, KylinAssistant serves an Anthropic Messages endpoint on `127.0.0.1`. It is off by default, requires a local client token, supports named upstream profiles and model mappings, and can pass requests through unchanged to an Anthropic-compatible upstream. No second process or runtime is added.

### One Shared Instance

Close the window and the assistant keeps running in the tray. A later CLI request is handed to that same instance. On a headless machine with no pending work, the assistant exits by itself instead of lingering.

---

## Quick Start

1. Download the latest build for your platform from the release page below.
2. Run the executable. On a desktop it starts in the tray; the main window opens only when you ask.
3. Open **Scheduled Shutdown** or **Disk Cleanup** from the left navigation rail.
4. Prefer a terminal? Run the same actions through the CLI; long jobs return an acknowledgement immediately unless you ask to wait.

---

## Download

| Platform | Download | Interface |
|----------|----------|-----------|
| Windows | [Latest Release](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest) | GUI + CLI |
| macOS | [Latest Release](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest) | GUI + CLI |
| Linux | [Latest Release](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest) | CLI |

Chinese users can download from [Gitee Releases](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest).

---

## Privacy

KylinAssistant runs entirely on the user's machine. There is no account, no telemetry, and no analytics. Shutdown schedules, cleanup rules, notes, settings, and removal logs stay local. The optional LLM bridge binds only to loopback and never exposes a listener to other hosts.

---

## Status

**Current status:** release

v0.1.4 is the official release. It is a maintenance version with no user-facing feature changes; the feature set above is the released baseline.

---

## Community

Follow the dedicated release repositories for version news and download links:

- [GitHub Releases](https://github.com/KylinLabAI/KylinAssistant-App/releases/latest)
- [Gitee Releases](https://gitee.com/KylinLab/KylinAssistant-App/releases/latest)
- Contact: kylinlab.tech
