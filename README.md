# Lumina 品牌视频导演

**简体中文** · [English](README.en.md)

把品牌简报、产品素材和一条选定的参考片，转成 Lumina 画布上的分镜、生成指令和可剪辑镜头。样例库保留了视频与原笔记的对应关系，可按编号向画布说明具体想借鉴的片段。

[下载 Skill 与视频样例 ZIP](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/lumina-brand-video.zip) · [查看 Skill](SKILL.md) · [作品索引](library/catalog.json)

## 第一次使用

1. 解压 ZIP，在浏览器中打开 `library/index.html`。按标题或编号找参考片，点击封面播放，记下相关时间点。
2. 前往 [Lumina 画布](https://ai.byteplus.com/lumina/zh/ai-canvas)，打开项目，放入产品照片、品牌字标和选中的 MP4。将 [SKILL.md](SKILL.md) 正文粘贴到 Canvas Agent，再补上品牌简报。使用文件型 Skill 的代理也可直接加载解压后的 `lumina-brand-video` 文件夹。
3. 明确要分镜、画布草稿，还是导出成片。用品牌方提供的原图、标识与文案验收生成结果。画布操作和精剪步骤见[执行说明](references/lumina-canvas.md)。

**可以直接发给画布的简报**

> 为「折光」折叠台灯制作一支 15 秒、9:16 的新品短片。受众是夜间阅读者，核心信息是灯臂可折叠。用我上传的产品侧面和铰链近照锁定结构。参考 R04 在 16.6 秒至 21.8 秒从人物与产品同框过渡到产品主视觉的手法。用暖色书页衔接灯身。最后叠加我提供的字标。先给我带入出点的分镜和逐镜画布指令。

[查看这份简报的四镜示例](references/lamp-brief.md) · [打开四条样片的时间码笔记](references/reference-cuts.md)

## 视频样例库

来源为小红书作者「马里亚纳仇人（有课）」。本次主页浏览到 72 张视频卡片，其中两条置顶重复。按笔记编号去重后共 **70 条**。片库中有 **25 个已校验的 MP4**，**45 条仅有原笔记链接**。统计范围为本次可见作品。[作者主页](https://www.xiaohongshu.com/user/profile/641436fd00000000110227ef)

| 文件 | 用途 |
| --- | --- |
| [离线片库](library/index.html) | 解压后可按标题、编号或收录状态筛选，支持本地播放和中英文切换。 |
| [作品索引](library/catalog.json) | 每条含原标题、编号、来源和本地文件状态。已归档的视频另含时长、尺寸、音轨、字节数和 SHA-256。 |
| [媒体文件夹](library/media/) | 按小红书笔记编号命名，保留网页播放版本的编码和音轨。 |

样片供选片和拆解，作品署名归原作者。新品牌成片使用项目自己的产品、字标、文案与获准使用的音画素材。
