# Configuration / 配置与使用

## Step 1 — Add your music / 第一步：放音乐
In your game directory (next to `.minecraft`), create a folder named `customdiscs_music` by default, and drop your `.ogg` files in. Subfolders are allowed for organizing.
在游戏目录（与 `.minecraft` 同级）创建默认名为 `customdiscs_music` 的文件夹，把 `.ogg` 音乐放进去，可用子文件夹分类。

## Step 2 — Set the music source path / 第二步：设置音乐源路径
- **Fabric**: with Mod Menu installed, find Neko Custom Discs in the Mods list → Configure; or open the settings screen directly.
  Fabric：装了 Mod Menu 后，在 Mods 列表找到 Neko Custom Discs → Configure，或直接打开设置界面。
- **Forge**: "Mods → Neko Custom Discs → Config", or the in-game config button.
  Forge：「Mods → Neko Custom Discs → 设置」或游戏内配置按钮。

In the UI, enter the music source path (relative to the game directory, default `customdiscs_music`), then click **Save & Rescan**. The mod scans every `.ogg`, generates a disc for each, and writes it into the dynamic resource pack.
界面里填音乐源路径（相对游戏目录，默认 `customdiscs_music`），点「保存并重新扫描」，模组会扫描所有 `.ogg` 并为每张生成唱片、写入动态资源包。

## Step 3 — Get a disc / 第三步：获取唱片
Three ways / 三种方式:
1. **Creative tab** — grab it from the **Neko Custom Discs** creative tab. / 创造标签页直接拿。
2. **Command** — `/customdiscs give <filename>` (see [Commands](Commands)). / 用命令发放。
3. **Crafting** — craft with the default recipe (enabled by default). / 用默认配方合成。

## Step 4 — Play it / 第四步：放进唱片机
Put the disc into a jukebox to play. The mod generates `jukebox_song` data for every disc, so the jukebox recognizes and plays it (this link is fixed on 26.x).
把唱片放进取唱片机即可播放。模组为每张唱片生成 `jukebox_song` 数据，唱片机能识别并发声（26.x 已修复该链路）。

## Dynamic resource pack / 动态资源包
The mod generates `resourcepacks/NekoCustomDiscs/` (sounds.json + ogg + pack.mcmeta + jukebox_song data). Usually auto-enabled; if not, enable it manually under Options → Resource Packs and refresh.
模组在 `resourcepacks/NekoCustomDiscs/` 生成资源包，一般自动启用；若没生效，到「选项 → 资源包」手动启用并刷新。
