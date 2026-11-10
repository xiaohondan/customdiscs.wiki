# Installation / 安装指南

## Preparation / 通用准备
Download the jar for your Minecraft version from **Modrinth**: https://modrinth.com/mod/nekocustomdiscs
从 Modrinth 下载对应游戏版本的 jar 文件。

Place it into your client `mods/` folder.
把 jar 放进客户端的 `mods/` 文件夹。

## Fabric
**Requirements / 前置依赖:**
- **Fabric Loader**
- **Fabric API**
- **Cloth Config API** (provides the config UI / 提供配置界面)
- **Mod Menu** (optional, adds the in-game settings entry / 可选，提供游戏内设置入口)

> 26.x also needs **Java 25** and Loader ≥ `0.20.1`. / 26.x 需要 Java 25 与 Loader ≥ 0.20.1。

## Forge
- Install **Forge** for your Minecraft version (see [Version Matrix](Version-Matrix)).
  安装对应版本的 Forge（见版本矩阵）。
- Drop the jar into `mods/`. / 把 jar 放进 `mods/`。
- Open settings via "Mods → Neko Custom Discs → Config", or the in-game config button.
  通过「Mods → Neko Custom Discs → 设置」或游戏内配置按钮打开设置。

## Resource Pack / 资源包
The mod generates a dynamic resource pack at `resourcepacks/NekoCustomDiscs/` (your music + disc data). It auto-enables in most cases; if not, go to Options → Resource Packs, move **NekoCustomDiscs** to the selected list, and refresh.
模组会在 `resourcepacks/NekoCustomDiscs/` 生成动态资源包（音乐 + 唱片数据）。多数情况自动启用；若未生效，到「选项 → 资源包」手动启用并刷新。
