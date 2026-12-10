# Lumina 品牌故事片导演

**简体中文** · [English](README-en.md)

上传一张品牌 Logo，再写下品牌背景和想讲的故事。Skill 会指导 Lumina Canvas Agent 从 70 条样片中自动选主参考，把它的画面构图、色光、镜头次序和揭示手法用于新故事，逐镜生成并剪辑成片。

[下载 Lumina Skill 导入包](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/lumina-brand-video.zip) · [下载 70 部原片与离线片库](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/brand-film-library.zip)

## 在画布里使用

1. 在 Skill 导入入口选择 **lumina-brand-video.zip**。如果界面让你选文件夹，先解压，选择直接包含 `SKILL.md` 的 `lumina-brand-video` 文件夹。专用导入包只含 `SKILL.md` 与 `references`。README 和完整媒体清单保留在 GitHub。原片库单独下载，无需导入。
2. 在画布启用这个 Skill，添加 Logo 原图，发送品牌背景和故事。受众、时长、画幅和片尾文案都可选填。
3. Agent 按故事选片，把主参考编号和时间点落实到分镜，再依据当前模型和画布权限生成、合成与导出。若平台弹出模型或用量确认，按实际提示完成确认。

> 我上传了「夜页」的 Logo。这是一家为夜班工作者提供阅读服务的品牌。我想讲：末班车走了，属于自己的十分钟才刚开始。请自动选一条样片，按它的拍法制作一支 20 秒竖屏品牌片，片尾使用我的 Logo。

## 两种参考来源

导入后即可使用 **70 张风格卡**。每张含三个实测时间点的画面观察、拍法、画幅、时长、画面变化候选和四段音量。比如 R04 通过暮色街景引出香氛，R18 用圆形背光凸显服装轮廓。卡片可离线检索，常规出片只需要 Logo 和故事。[样片索引](references/library-index.md) · [分镜示例](references/example.md)

**直接使用原片作为视频参考**时，模型还需要能读到相应 MP4。可以在制作画布放入按编号命名的片段，也可以由维护者一次性为这个工作区生成带 70 个原片资源引用的 Skill 包。之后使用者仍只提交 Logo 和故事。选择支持视频参考的模型时，Agent 优先绑定实际素材；其他情况下采用风格卡。生成结果的还原程度取决于模型、参考输入及项目内容。

## 为工作区接入原片

下载并解压原片库，双击 `library/index.html` 可以按编号或视觉手法浏览与播放。原片保留提供文件的音画内容，命名为 `R01.mp4` 至 `R70.mp4`。文件校验值在[媒体清单](library/catalog.json)。

有已登录的 Lumina CLI 和 Python 3.9+ 时，在解压后的 `library` 目录运行下列命令。把 Skill ZIP 的路径替换为实际位置。工具会向当前 Lumina 账号暂存这 70 个视频，并把返回的资源引用写入一个新的文本导入包。相同工作区、相同输出路径重跑可续传。切换工作区请选新输出路径。

```sh
python3 connect_library.py /path/to/lumina-brand-video.zip --output ./my-workspace-skill.zip
```

将生成的 `my-workspace-skill.zip` 导入同一工作区。按编号关联素材后，Agent 可在支持该资源和输入类型的画布节点上调用原片。工作区版 ZIP 和同名 SQLite 续传记录由维护者本地保管。[Lumina 官方 CLI](https://ai.byteplus.com/lumina/en/cli)

参考片作者为「马里亚纳仇人（有课）」。用样片学习镜头表达，使用本项目的品牌标识、人物、故事和音轨制作新片。
