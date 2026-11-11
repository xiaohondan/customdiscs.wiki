# Architecture / 系统架构

> This page explains how Neko Custom Discs works internally — for developers and advanced users. For player setup, see [Installation](Installation) and [Configuration](Configuration).
> 本页说明 Neko Custom Discs 的内部工作原理，面向开发者与进阶用户。玩家使用请见[安装指南](Installation)与[配置与使用](Configuration)。

## Overview / 概述

**English**
Neko Custom Discs is a Fabric / Forge mod that turns local `.ogg` music files into custom Minecraft music discs. It provides an in-game configuration interface (via Cloth Config) to scan user-designated directories for audio assets, dynamically register custom record items, and write runtime resource packs. The codebase supports **21 Minecraft versions** per loader (`1.20.1` → `26.3`), organized into two build trees (`legacy/` and `modern26/`). Distribution uses prebuilt jars in `dist/` synchronized automatically to Modrinth via a version manifest.

**中文**
Neko Custom Discs 是一款 Fabric / Forge 模组，作用是把玩家本地的 `.ogg` 音乐文件变成 Minecraft 里的自定义音乐唱片。它通过 Cloth Config 提供游戏内配置界面，扫描用户指定的本地目录寻找音频素材，动态注册自定义唱片物品，并在运行时写出运行时资源包。每个加载器支持 **21 个 Minecraft 版本**（从 `1.20.1` 到 `26.3`），源码分为两套构建树：`legacy/`（旧版）与 `modern26/`（26.x 新版）。分发方式是在 `dist/` 目录预编译好所有版本成品 jar，借助版本清单 `release-manifest.json` 自动同步到 Modrinth。

## Core Capabilities / 核心能力

- In-game configuration UI via **Cloth Config**. / 通过 Cloth Config 提供游戏内配置界面。
- Scans a user-designated local directory for audio assets. / 扫描用户指定的本地目录寻找音频素材。
- Dynamically registers custom record items. / 动态注册自定义唱片物品。
- Writes a runtime resource pack so the client can play the music. / 在运行时写出资源包，让客户端能播放音乐。

## Engineering Scale / 工程规模

- **21** Minecraft versions per loader, `1.20.1` → `26.3`. / 每个加载器支持 21 个 Minecraft 版本，从 1.20.1 到 26.3。
- Two independent build trees: `legacy/` and `modern26/`. / 两套独立构建树：legacy/ 与 modern26/。
- Prebuilt jars in `dist/` + `release-manifest.json` drive automatic Modrinth sync. / dist/ 中的预编译 jar 配合 release-manifest.json 实现 Modrinth 自动同步。

## System Architecture & Code Entities / 系统架构与代码实体

**English**
The mod core bridges user-facing configuration paths with runtime asset loading and item registration: a configuration entry point (Cloth Config screen) → a directory scanner that discovers `.ogg` assets → dynamic record-item registration → a runtime resource-pack writer that mounts `CustomDiscs` so the client can play the audio. Two notable code-level flows are the **Initialization and UI Component Mapping** (runtime entry points and config UI classes) and the **Command Execution Flow** (player input → inventory item modification).

**中文**
模组核心把「面向用户的配置路径」与「运行时资源加载」「物品注册」三者桥接起来：配置入口（Cloth Config 界面） → 扫描目录发现 `.ogg` 素材 → 动态注册唱片物品 → 运行时写出资源包并挂载 `CustomDiscs`，使客户端能播放音频。两段关键的代码级流程是**初始化与 UI 组件映射**（运行时入口与配置界面类）以及**命令执行流**（玩家输入 → 物品栏修改）。

> Note: the original DeepWiki presents these flows as diagrams whose code blocks point to `legacy/README.md`. This page summarizes their responsibilities in prose.
> 注：原 DeepWiki 以图示呈现这两段流程，其代码块指向 `legacy/README.md`。本页以文字概述其职责。

## Resource Pack Auto-Mounting / 资源包自动挂载

**English**
To make custom audio audible, the mod dynamically writes a temporary resource-pack structure:

1. **Directory Generation / 目录生成**: Files are compiled into `resourcepacks/CustomDiscs/`.
2. **Asset Structure / 素材结构**: The mod writes `assets/customdiscs/sounds.json` alongside the copied `.ogg` assets.
3. **Runtime Mounting / 运行时挂载**: A best-effort invocation of `ResourcePackManager` (legacy) or `PackRepository` (modern 26.x) tries to auto-activate the `CustomDiscs` resource pack. If it fails, enable it manually under `Options` → `Resource Packs`.

**中文**
为了让自定义音频被听见，模组动态写出一个临时资源包结构：

1. **目录生成**：文件被编译进 `resourcepacks/CustomDiscs/`；
2. **素材结构**：模组写出 `assets/customdiscs/sounds.json`，并一并复制 `.ogg` 音频素材；
3. **运行时挂载**：模组以「尽力而为」方式调用 `ResourcePackManager`（legacy）或 `PackRepository`（modern26），尝试在运行时自动激活 `CustomDiscs` 资源包。若失败，请手动在「选项 → 资源包」启用。

## Known Limitations / 已知限制

See [Troubleshooting](Troubleshooting) for the full list — 1.21+ jukebox playback gap, client-sided only, and best-effort resource-pack mounting.
已知限制请见[故障排查](Troubleshooting)：1.21+ 唱片机播放缺口、仅客户端加载、资源包挂载尽力而为。
