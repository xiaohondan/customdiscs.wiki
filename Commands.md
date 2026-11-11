# Commands / 命令参考

| Command / 命令 | Description / 说明 |
| --- | --- |
| `/customdiscs give <id>` | Give yourself one custom disc named `<id>`. / 给自己一张名为 `<id>` 的自定义唱片。 |
| `/customdiscs give <id> <amount>` | Give yourself `<amount>` (1–64) discs. / 给自己 `<数量>`（1–64）张。 |

- `<id>`: the music file name converted to **lowercase** and without the `.ogg` extension. E.g. for `My_Song.ogg`, use `/customdiscs give my_song`.
  `<id>` 为音乐文件名**转为小写**并去掉 `.ogg` 后缀。例如文件是 `My_Song.ogg`，就用 `/customdiscs give my_song`。
- Discs are registered at game start from the music folder, so `<id>` is simply the file name you dropped in.
  唱片在游戏启动时按音乐文件夹内容注册，因此 `<id>` 就是你放入的文件名。
- Requires the appropriate permission (available in singleplayer by default; on a server, OP or a granted permission is needed).
  需要相应权限（单机默认可用；服务器需 OP 或赋予权限）。
- The command is identical on both Fabric and Forge. / Fabric 与 Forge 两版命令完全一致。

**Other ways to obtain discs / 其他获取方式:**
- **Creative tab** — every disc appears under the **Neko Custom Discs** Creative tab. / 每张唱片都出现在「Neko Custom Discs」创造标签页下。
- **Crafting** — by default you can craft a disc by surrounding paper with gold ingots; the recipe toggle lives in the config. / 默认可用「金锭围纸」合成唱片，配方开关在配置界面里。
