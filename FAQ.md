# FAQ / 常见问题

**Q: No sound from the jukebox? / 放进唱片机没声音？**
A: Make sure the disc is from this mod (Creative tab or `/customdiscs give`), not a vanilla one. The mod generates `jukebox_song` data per disc (fixed on 26.x). If still silent, the resource pack is likely off — see [Troubleshooting](Troubleshooting).
确认唱片来自本模组而非原版；模组已为每张生成 jukebox_song 数据。若仍不响，多半是资源包未启用（见故障排查）。

**Q: The dynamic resource pack didn't enable automatically? / 动态资源包没自动启用？**
A: Options → Resource Packs, move **NekoCustomDiscs** to selected and refresh. Auto-mount is best-effort.
到「选项 → 资源包」手动启用并刷新。自动挂载为 best-effort。

**Q: The mod won't load on a dedicated server? / 专用服务器不加载？**
A: It is client-sided; dedicated servers don't load it. Server support needs a different build.
当前为客户端加载，专用服务器不加载。

**Q: Added music but it doesn't appear? / 加了音乐没出现？**
A: Click **Save & Rescan** or restart the game. Discs register at startup.
点「保存并重新扫描」或重启游戏。

**Q: What audio format is supported? / 支持什么格式？**
A: Only `.ogg`. Transcode others first.
仅 `.ogg`，其他格式请先转码。

**Q: What path for the music source? / 音乐源路径填什么？**
A: A folder relative to the game directory (default `customdiscs_music`), or an absolute path.
相对游戏目录的文件夹名（默认 customdiscs_music）或绝对路径。
