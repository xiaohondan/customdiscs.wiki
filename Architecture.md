# Architecture / 系统架构

> This page explains how Neko Custom Discs works internally — for developers and advanced users. For player setup, see [Installation](Installation) and [Configuration](Configuration).
> 本页说明 Neko Custom Discs 的内部工作原理，面向开发者与进阶用户。玩家使用请见[安装指南](Installation)与[配置与使用](Configuration)。

## Overview / 概述

**English**
Neko Custom Discs is a Fabric / Forge mod that turns local `.ogg` music files into custom Minecraft music discs. It provides an in-game configuration interface (via Cloth Config) to scan user-designated directories for audio assets, dynamically register custom record items, and write runtime resource packs. Each loader supports **21 Minecraft versions** (`1.20.1` → `26.3`), organized into two build trees (`legacy/` and `modern26/`). Distribution uses prebuilt jars in `dist/` synchronized automatically to Modrinth via a version manifest.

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

## Getting Started & User Guide / 快速上手与用户指南

This section covers installation prerequisites, the runtime dependencies for both the `legacy` (`1.20.1`–`1.21.11`) and `modern` (`26.1`–`26.3`) source trees, local music-folder configuration, command usage, runtime resource-pack mounting, and known technical limitations.
本段覆盖安装前置条件、legacy 与 modern 两套源码树各自的运行依赖、本地音乐文件夹配置、命令用法、资源包自动挂载，以及已知的技术限制。

### Prerequisites & Runtime Dependencies / 前置条件与运行依赖

**English**
For the mod to run, the target Minecraft instance needs the matching loader and libraries. Because the code is split into `legacy` and `modern26` trees, the required Java runtime and dependency versions differ.

| Minecraft range | Java | Fabric Loader | Fabric API | Cloth Config API | Mod Menu (optional) |
| --- | --- | --- | --- | --- | --- |
| `1.20.1`–`1.21.11` (Legacy) | Java 21 | ≥ 0.14.21 | per MC version | per MC version | per MC version |
| `26.1`–`26.3` (Modern) | **Java 25** | ≥ 0.20.1 | `0.145.1+26.1` to `0.165.2+26.3` | `26.1.154` to `26.3.159` | `18.0.2` to `21.0.0` |

> Key point: the `modern26` tree (26.x) mandates **Java 25** — a Mojang requirement introduced after 26.1; the `legacy` tree runs fine on Java 21.
> 关键点：modern26 树（26.x）强制要求 **Java 25**，这是 Mojang 在 26.1 之后引入的要求；legacy 树使用 Java 21 即可。

**中文**
要让 Neko Custom Discs 正常运行，目标 Minecraft 实例需要对应的模组加载器与库环境。由于代码分为 legacy 与 modern26 两套树，所需的 Java 运行时与依赖版本也不同。

| Minecraft 版本范围 | 所需 Java | Fabric Loader | Fabric API | Cloth Config API | Mod Menu（可选） |
| --- | --- | --- | --- | --- | --- |
| `1.20.1`–`1.21.11`（Legacy） | Java 21 | ≥ 0.14.21 | 跟随 MC 版本 | 跟随 MC 版本 | 跟随 MC 版本 |
| `26.1`–`26.3`（Modern） | **Java 25** | ≥ 0.20.1 | `0.145.1+26.1` 至 `0.165.2+26.3` | `26.1.154` 至 `26.3.159` | `18.0.2` 至 `21.0.0` |

> 关键点：modern26 树（26.x）强制要求 **Java 25**，这是 Mojang 在 26.1 之后引入的要求；legacy 树使用 Java 21 即可。

### Music Source Folder & Scanning / 音乐源文件夹配置与扫描

**English**
On game launch the mod scans a designated local directory for `.ogg` (Ogg Vorbis) files. MP3 and WAV are **not supported** by the underlying Minecraft sound engine unless pre-converted.

- **Default music source**: a folder named `customdiscs_music` next to the game directory (alongside `.minecraft`); subfolders are allowed.
- **Transcode example** (mp3 → ogg): `ffmpeg -i input.mp3 -c:a libvorbis output.ogg`
- **In-game config**: open `Esc` → `Mods` → `Neko Custom Discs` → `Configure`, edit the music-source path (relative to the game directory, or an absolute path), then click **Save & Rescan**. The mod scans every `.ogg`, generates a disc per file, and writes it into the dynamic resource pack. After adding or removing files, **restart the game** to trigger re-registration.

**中文**
模组在游戏启动时会扫描一个指定的本地目录，寻找 `.ogg`（Ogg Vorbis）音频文件。MP3 与 WAV 格式在底层 Minecraft 音效引擎中**不被支持**（除非事先转换好）。

- **默认音乐源**：在游戏目录（与 `.minecraft` 同级）下名为 `customdiscs_music` 的文件夹，可用子文件夹分类。
- **转码示例**（mp3 → ogg）：`ffmpeg -i input.mp3 -c:a libvorbis output.ogg`
- **游戏内配置**：依次打开 `Esc` → `Mods` → `Neko Custom Discs` → `Configure`，修改音乐源路径（相对游戏目录或绝对路径），点「保存并重新扫描」。模组会扫描所有 `.ogg`，为每张生成唱片并写入动态资源包。新增或删除文件后，**重启游戏**以触发唱片的重新注册。

### Item Acquisition & Command / 物品获取与命令执行

**English**
Every scanned `.ogg` file yields a dynamically generated custom record item. There are three ways to obtain it:

1. **Creative Tab** — under a custom creative tab named `Custom Discs`.
2. **Command** — `/customdiscs give <id> [amount]`, where `<id>` is the source file name **lowercased with the `.ogg` extension removed** (e.g. `my_song.ogg` → `/customdiscs give my_song`). Identical on both Fabric and Forge.
3. **Crafting** — surround paper with the core material (gold ingot by default).

**中文**
每一个被扫描到的 `.ogg` 文件都会动态生成一个对应的自定义唱片物品。获取渠道主要有三种：

1. **创造模式物品栏**：放在名为 `Custom Discs` 的自定义创造标签页下；
2. **命令**：使用 `/customdiscs give <id> [数量]`，其中 `<id>` 对应源文件名**转为小写并去掉 `.ogg` 后缀**（例如 `my_song.ogg` → `/customdiscs give my_song`）。Fabric 与 Forge 两版命令完全一致；
3. **合成配方**：用纸张围住核心材料（默认是金锭）来合成。

### Resource Pack Auto-Mounting / 资源包自动挂载架构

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

### Known Limitations / 已知限制与技术约束

**English**
Users and developers should note these explicit functional limits before deployment:

1. **1.21+ jukebox playback gap**: from Minecraft 1.21 onward, physical jukebox playback requires the `JukeboxSong` data-driven registry. Because the dynamic resource-pack generator only emits `assets` (`sounds.json` + `.ogg`) and **not** `data/minecraft/jukebox_song/*.json` data-pack definitions, custom discs inserted into a jukebox on 1.21+ **may stay silent**.
2. **Client-sided only**: `fabric.mod.json` declares `environment: "client"`. Dedicated servers therefore **do not load** the mod, and `/customdiscs give` is unavailable in a pure-server environment (unless the value is changed to `"*"`).
3. **Best-effort resource-pack mounting**: runtime mounting is non-blocking and falls back as needed; occasionally players may still need to activate the pack manually via the in-game resource-pack menu.

**中文**
在部署前，用户与开发者都应注意以下明确的功能限制：

1. **1.21+ 唱片机播放缺口**：Minecraft 1.21 及之后，物理唱片机的播放需要 `JukeboxSong` 数据驱动注册表。由于动态资源包生成器只输出 `assets`（`sounds.json` 与 `.ogg`），而**没有输出** `data/minecraft/jukebox_song/*.json` 数据包定义，因此在 1.21+ 版本上，自定义唱片插入唱片机后**可能不发声**。
2. **环境限制（仅客户端）**：`fabric.mod.json` 中声明的 `environment` 值为 `"client"`。因此专用服务器**不会加载**本模组，纯服务器环境下 `/customdiscs give` 命令不可用（除非把该值改为 `"*"`）。
3. **资源包挂载为尽力而为**：运行时的资源包挂载是非阻塞、依赖回退机制的，偶尔仍可能需要玩家通过游戏内资源包菜单手动激活。

> For player-facing troubleshooting steps, see [Troubleshooting](Troubleshooting). / 玩家向的排查步骤请见[故障排查](Troubleshooting)。
