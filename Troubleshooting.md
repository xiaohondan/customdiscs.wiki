# Troubleshooting / 故障排查

**No sound / disc doesn't play in the jukebox? / 放进唱片机没声音？**
Make sure the disc comes from this mod (Creative tab or `/customdiscs give`), not a vanilla disc. The mod generates `jukebox_song` data for every disc (fixed on 26.x). If still silent, the resource pack is likely disabled — see below.
确认唱片来自本模组（创造标签页或命令），而非原版唱片。模组已为每张生成 `jukebox_song` 数据；若仍不响，多半是资源包未启用（见下）。

**Dynamic resource pack didn't auto-enable? / 动态资源包没自动启用？**
Go to Options → Resource Packs, move **NekoCustomDiscs** from available to selected, and refresh. Auto-mount is best-effort; enable manually if it fails.
到「选项 → 资源包」把 NekoCustomDiscs 移到已选列表并刷新。自动挂载为 best-effort，失败请手动启用。

**Mod won't load on a dedicated server? / 专用服务器上模组不加载？**
The mod is client-sided; the dedicated server does not load it. For server support, the build must be changed and verified.
当前为客户端加载，专用服务器不加载模组；若需服务端支持需另改构建。

**Added new music but it doesn't show up? / 加了新音乐但游戏里没出现？**
Click **Save & Rescan** in the settings, or restart the game. Discs register at startup from the music folder.
在设置界面点「保存并重新扫描」或重启游戏。唱片在启动时按音乐文件夹内容注册。

**What audio format is supported? / 支持什么音频格式？**
Only `.ogg` (Minecraft's native sound format). Transcode other formats first.
仅支持 `.ogg`（Minecraft 原生音效格式），其他格式请先转码。

**What path should I use for the music source? / 音乐源路径填什么？**
A folder name relative to the game directory (default `customdiscs_music`), or an absolute path. The settings UI explains it.
相对游戏目录的文件夹名（默认 `customdiscs_music`）或绝对路径，设置界面内有说明。
