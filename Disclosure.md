# Disclosure / 如实披露

> If a platform asks about AI-generated content or the project's origin, answer honestly per this page — no hiding, no rewriting to dodge the question.
> 平台若询问 AI 生成内容或项目来源，按本页如实回答，不隐瞒、不改写规避。

1. **Relation to same-named projects / 与同名项目的关系**
   There is another mod named "Custom Discs" on the market; per the author's understanding it has incomplete version support or has stopped updating. **Neko Custom Discs** is entirely unrelated — an independent redesign and implementation with no copied, ported, or rewritten source code or assets from that project. **No plagiarism.**
   市面上另有同名 Custom Discs 项目，据作者了解其存在支持版本不全或已停止更新的情况。本项目与其无任何关联，系重新自行设计、独立实现，未复制、移植或改写其任何源代码与素材，无任何借鉴与抄袭。

2. **AI-generated content / AI 生成内容**
   The repository source was AI-assisted, implemented against the official public API docs of Fabric / Fabric API / Cloth Config (Forge against Forge / MinecraftForge official docs).
   本仓库源码由 AI 辅助生成，实现依据为 Fabric / Fabric API / Cloth Config 官方公开 API 文档（Forge 依据 Forge / MinecraftForge 官方文档）。

3. **Test status / 测试状态**
   - Fabric `1.0.0-26.3` was tested in-game by the author on Minecraft 26.3; the other 20 versions passed build / CRC / class-count / metadata checks only.
     Fabric 1.0.0-26.3 已由作者在 26.3 实机测试通过；其余 20 版仅通过编译、CRC、class 数与元数据校验。
   - Forge: all 21 versions passed build / CRC / class-count / metadata checks (verification all PASS), not yet individually in-game tested.
     Forge 21 版均通过编译、CRC、class 数与元数据校验，尚未逐版实机验证。

4. **Known limitations / 已知功能缺口**
   - Some versions are not in-game tested. / 部分版本未做实机验证。
   - Early versions once lacked `jukebox_song` data (jukebox silent); fixed on 26.x. / 早期版本曾缺 jukebox_song 数据，26.x 已修复。
   - Client-sided only; dedicated servers don't load it. / 当前客户端加载，专用服务器不加载。
   - Resource pack auto-mount is best-effort. / 资源包自动挂载为 best-effort。
   - CurseForge uploads are currently manual; auto-sync is wired to Modrinth only. / CurseForge 目前仍手动上传，自动同步只接了 Modrinth。
