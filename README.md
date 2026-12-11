# AI视频制作

这是一个用于 AI 视频和口播剪辑的 Codex skill。它以周惊蛰的八步流程为框架，按本期素材和交付要求选择步骤；已有真人口播时可以直接从粗剪开始。

## 安装与使用

1. 将 [`skills/ai-video-production`](skills/ai-video-production/) 整个目录复制到 Codex 用户级技能目录 `~/.codex/skills/ai-video-production/`，保留 `SKILL.md` 和 `AI视频制作.md` 在同一目录。
2. 在 Codex 中输入 `$ai-video-production`，说明素材路径、目标时长、画幅、风格和交付文件。例如：`$ai-video-production 剪这段口播：D:\素材\口播.mp4，压缩停顿、加同步字幕，导出竖屏视频。`
3. 先审约 30 秒代表性样片，确认剪口、字幕和音画同步后再导出全片。剪完若要记录可复用经验，说“记下这次剪辑经验”。

## Skill 内容

入口为 [`SKILL.md`](skills/ai-video-production/SKILL.md)，完整操作说明见 [`AI视频制作.md`](skills/ai-video-production/AI视频制作.md)。八步包括：

1. ChatCut 与口播剪辑：识别口误、停顿，制作带时间戳字幕和粗剪。
2. 选择框架：按任务使用 HyperFrames、Remotion 和 FFmpeg。
3. 制作 IP 形象：角色母图、动作和循环素材。
4. 数字人、配音与时间戳：准备人物和声音素材并对齐音画。
5. 生成镜头：逐镜描述并检查角色、动作和风格一致性。
6. 代码渲染：将字幕、标签和动效对齐定稿时间轴。
7. 质检：检查剪口、字幕、数字、隐私信息和导出参数。
8. 经验沉淀：仅在用户明确要求时更新流程文件，记录经过验证的做法。

具体工具和步骤按本期素材选择。使用数字人或声音样本时，应使用本人或已获授权的素材。
