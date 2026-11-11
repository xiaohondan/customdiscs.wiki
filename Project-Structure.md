# Project Structure / 项目结构

> How the source repository is organized and built. For the internal architecture and player guide, see [Architecture](Architecture). For player docs, see [Home](Home).
> 仓库如何组织与构建。内部架构与玩家指南请见[系统架构](Architecture)，玩家文档请见[首页](Home)。

## Root Directory Structure / 根目录结构

**English**
The repository root holds configuration files, automation pipelines, branding assets, and the primary source trees supporting 21 Minecraft versions (plus a Forge tree):

```
.
├── .github/workflows/publish-modrinth.yml   # Automated Modrinth sync CI pipeline
├── release-manifest.json                    # Single source of truth for 21 version releases
├── tools/sync_modrinth.py                   # Idempotent Modrinth synchronization script
├── dist/                                    # Prebuilt binaries for all 21 target versions (~588 KB)
├── legacy/                                  # Source tree for MC 1.20.1–1.21.11 (Yarn + JDK 21)
├── modern26/                                # Source tree for MC 26.1–26.3 (Mojang official names + JDK 25)
├── forge/                                   # Source tree for 21 Forge-version builds (1.20.1–26.3)
├── icon.png / icon-256.png                  # Project and Mod Menu branding assets
├── LICENSE                                  # MIT License
└── .gitignore                               # Build caches, Loom caches, credential exclusions
```

**中文**
仓库根目录放置配置文件、自动化流水线、品牌素材，以及支撑 21 个 Minecraft 版本的主源码树（另有 Forge 树）：

```
.
├── .github/workflows/publish-modrinth.yml   # 自动同步到 Modrinth 的 CI 流水线
├── release-manifest.json                    # 21 个版本发布的唯一事实来源
├── tools/sync_modrinth.py                   # 幂等的 Modrinth 同步脚本
├── dist/                                    # 全部 21 个目标版本的预编译成品（约 588 KB）
├── legacy/                                  # MC 1.20.1–1.21.11 的源码树（Yarn 映射 + JDK 21）
├── modern26/                                # MC 26.1–26.3 的源码树（Mojang 官方命名 + JDK 25）
├── forge/                                   # 21 个 Forge 版本源码树（1.20.1–26.3）
├── icon.png / icon-256.png                  # 项目与 Mod Menu 品牌素材
├── LICENSE                                  # MIT 许可证
└── .gitignore                               # 构建缓存、Loom 缓存、凭据排除
```

## Codebase Bifurcation / 代码分叉原因

**English**
The source is split into two independent trees (`legacy/` and `modern26/`) because Minecraft changed fundamentally at 26.1 — it dropped runtime obfuscation and raised the minimum Java requirement.

| Dimension / 维度 | `legacy/` (1.20.1–1.21.11) | `modern26/` (26.1–26.3) |
| --- | --- | --- |
| Target Java Version / 目标 Java | Java 21 | **Java 25** (Mojang 26.1+) |
| Gradle Engine / Gradle 引擎 | Gradle 8.14 | Gradle 9.8.2 |
| Fabric Loom Plugin / Loom 插件 | `fabric-loom` 1.10 / 1.12 / 1.13 | `net.fabricmc.fabric-loom` 1.20.0-alpha.19 |
| Obfuscation Mappings / 混淆映射 | Yarn Mappings | **None** (Mojang official names) |
| Key Identifiers / 关键标识 | Yarn names, `MusicDiscItem`, `jukeboxPlayable` | Mojang names (`Component`, `Item.Properties`, `PackRepository`) |

Both trees deliver identical player-facing features — only the build toolchain and Java runtime differ, which is why 26.x needs Java 25. The mod's technical id (`customdiscs`) stays identical across every version to preserve save compatibility.
两套构建树提供完全相同的玩家功能，仅工具链与 Java 运行时不同，这也是 26.x 需要 Java 25 的原因。模组的 mod 技术标识（`customdiscs`）在所有版本中保持一致，以保证存档兼容。

**中文**
源码拆成两套独立构建树（`legacy/` 与 `modern26/`），是因为 Minecraft 在 **26.1** 发生根本变化：放弃运行时混淆，并提高了底层 Java 要求。

| 维度 | `legacy/`（MC 1.20.1–1.21.11） | `modern26/`（MC 26.1–26.3） |
| --- | --- | --- |
| 目标 Java 版本 | Java 21 | **Java 25**（Mojang 26.1+ 强制） |
| Gradle 引擎 | Gradle 8.14 | Gradle 9.8.2 |
| Fabric Loom 插件 | `fabric-loom` 1.10 / 1.12 / 1.13 | `net.fabricmc.fabric-loom` 1.20.0-alpha.19 |
| 混淆映射 | Yarn Mappings | **无**（Mojang 官方命名） |
| 主要代码标识符 | Yarn 类名、`MusicDiscItem`、`jukeboxPlayable` | Mojang 官方命名（`Component`、`Item.Properties`、`PackRepository`） |

两套构建树提供完全相同的玩家功能，仅工具链与 Java 运行时不同，这也是 26.x 需要 Java 25 的原因。模组的 mod 技术标识（`customdiscs`）在所有版本中保持一致，以保证存档兼容。

## Distribution Artifacts / 分发产物与清单存储

**English**
`dist/` stores prebuilt `.jar` files for all 21 versions, with `release-manifest.json` as the authoritative metadata registry (version slugs, loaders, dependency mappings, changelogs, SHA1 hashes). Prebuilding avoids rebuilding 21 Loom chains per release (4–13 min each), guaranteeing determinism, instant reproducibility, and fast CI sync.

**中文**
`dist/` 存放全部 21 个版本的预编译 `.jar`，并配套 `release-manifest.json` 作为权威元数据登记表（版本 slug、加载器、依赖映射、更新日志、SHA1 哈希）。预编译避免了每次发布重建 21 条 Loom 链（每个 4–13 分钟），保证了确定性、即时的可复现性，以及快速的 CI 同步。

## Automation & Tooling / 自动化、工具与忽略项

**English**
- **CI**: `.github/workflows/publish-modrinth.yml` triggers on pushes touching `dist/**` or `release-manifest.json`, mirroring releases to Modrinth.
- **Sync script**: `tools/sync_modrinth.py` compares local SHA1 against remote state, creating missing versions or replacing mismatched binaries (idempotent).
- **`.gitignore`**: excludes Gradle build caches (`.gradle/`, `build/`, `build26/`), Python bytecodes (`__pycache__/`), heavy client jars (`tools/26.3-client.jar`, `loom-cache/`), and local secrets (`.env`, tokens).

**中文**
- **CI**：`.github/workflows/publish-modrinth.yml` 在推送改动 `dist/**` 或 `release-manifest.json` 时触发，把发布内容镜像到 Modrinth。
- **同步脚本**：`tools/sync_modrinth.py` 比对本地 SHA1 与远端状态，创建缺失版本或替换不匹配二进制（幂等）。
- **`.gitignore`**：排除 Gradle 构建缓存（`.gradle/`、`build/`、`build26/`）、Python 字节码（`__pycache__/`）、较大的客户端 jar（`tools/26.3-client.jar`、`loom-cache/`），以及本地密钥（`.env`、token）。

## Forge & Platforms / Forge 与发布平台

**English**
Besides Fabric, the project ships **21 Forge-version builds** (`1.20.1`–`26.3`) in the `forge/` directory. The technical identifier is uniformly `customdiscs` (mod id / package / jar / command / resource-pack path / GitHub repo `xiaohondan/customdiscs`) to preserve save compatibility. Public name: **Neko Custom Discs**; author: 小红蛋; license: MIT. Distributed on **Modrinth** and **CurseForge**.

**中文**
除 Fabric 外，本项目另有 **21 个 Forge 版本**（覆盖 `1.20.1`–`26.3`），源码位于 `forge/` 目录。技术标识统一为 `customdiscs`（mod id / 包名 / jar 名 / 命令 / 资源包路径 / GitHub 仓库 `xiaohondan/customdiscs` 均保持不变，以保证存档兼容）。对外名：**Neko Custom Discs**；作者：小红蛋；许可证：MIT。发布平台：**Modrinth** 与 **CurseForge**。
