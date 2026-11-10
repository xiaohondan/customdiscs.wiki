# Commands / 命令参考

| Command / 命令 | Description / 说明 |
| --- | --- |
| `/customdiscs give <id>` | Give yourself one custom disc named `<id>`. / 给自己一张名为 `<id>` 的自定义唱片。 |
| `/customdiscs give <id> <amount>` | Give yourself `<amount>` (1–64) discs. / 给自己 `<数量>`（1–64）张。 |

- `<id>`: the music file name without the `.ogg` extension. E.g. for `my_song.ogg`, use `/customdiscs give my_song`.
  `<id>` 为音乐文件名（去掉 `.ogg` 后缀）。例如文件是 `my_song.ogg`，就用 `/customdiscs give my_song`。
- Discs are registered at game start from the music folder, so `<id>` is simply the file name you dropped in.
  唱片在游戏启动时按音乐文件夹内容注册，因此 `<id>` 就是你放入的文件名。
- Requires the appropriate permission (available in singleplayer by default; on a server, OP or a granted permission is needed).
  需要相应权限（单机默认可用；服务器需 OP 或赋予权限）。
- The command is identical on both Fabric and Forge. / Fabric 与 Forge 两版命令完全一致。
