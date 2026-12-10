# Lumina 品牌故事片导演

**简体中文** · [English](README-en.md)

上传一张品牌图，写一句想表达的理念、情绪或故事。Lumina 画布 Agent 可以照 MULTRA 标准案例，把标志、海报或包装里的图形做成动态品牌短片，也可以从 71 条样片中选取叙事参考，逐镜生成、剪辑并导出视频。

[下载 Lumina Skill 导入包](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/lumina-brand-video.zip) · [下载 71 部原片与离线片库](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/brand-film-library.zip)

## 在画布里使用

1. 在 Skill 导入入口选择 **lumina-brand-video.zip**。如果界面让你选文件夹，先解压，选择直接包含 `SKILL.md` 的 `lumina-brand-video` 文件夹。专用导入包只含 `SKILL.md` 与 `references`。README 和完整媒体清单保留在 GitHub。原片库单独下载，无需导入。
2. 在画布启用这个 Skill，添加品牌图，用一句话描述想表达的内容。受众、时长、画幅和片尾文案都可选填。
3. Agent 按故事选片，把主参考编号和时间点落实到分镜，再依据当前模型和画布权限生成、合成与导出。若平台弹出模型或用量确认，按实际提示完成确认。

> 上传自己的品牌图，输入“让不同的创意从各自的轨迹出发，最后交汇成一个整体。参考 MULTRA，做成一支 15 秒的趣味图形短片，片尾用我上传的原图。”

> 我上传了「夜页」的 Logo。这是一家为夜班工作者提供阅读服务的品牌。我想讲：末班车走了，属于自己的十分钟才刚开始。请自动选一条样片，按它的拍法制作一支 20 秒竖屏品牌片，片尾使用我的 Logo。

## 两种参考来源

R01–R70 各含三个实测时间点。R71 将用户提供的 MULTRA 静态品牌图和 60 秒成片配成一组，以七段时间记录纸面色点、立体图形、绘图机和原标落版的演变，并附 15 秒改编分镜。[MULTRA 标准案例](references/multra.md) · [全部样片](references/library-index.md) · [叙事分镜示例](references/example.md)

**直接使用原片作为视频参考**时，模型还需要能读到相应 MP4。可以在制作画布放入按编号命名的片段，也可以由维护者一次性为这个工作区生成带 71 个原片资源引用的 Skill 包。之后使用者仍只提交一张品牌图和一段文字。选择支持视频参考的模型时，Agent 优先绑定实际素材；其他情况下采用风格卡。生成结果的还原程度取决于模型、参考输入及项目内容。

## 为工作区接入原片

下载并解压原片库，双击 `library/index.html` 可以按编号或视觉手法浏览与播放。原片保留提供文件的音画内容，命名为 `R01.mp4` 至 `R71.mp4`。文件校验值在[媒体清单](library/catalog.json)。

有已登录的 Lumina CLI 和 Python 3.9+ 时，在解压后的 `library` 目录运行下列命令。把 Skill ZIP 的路径替换为实际位置。工具会向当前 Lumina 账号暂存这 71 个视频，并把返回的资源引用写入一个新的文本导入包。相同工作区、相同输出路径重跑可续传。切换工作区请选新输出路径。

```sh
python3 connect_library.py /path/to/lumina-brand-video.zip --output ./my-workspace-skill.zip
```

将生成的 `my-workspace-skill.zip` 导入同一工作区。按编号关联素材后，Agent 可在支持该资源和输入类型的画布节点上调用原片。工作区版 ZIP 和同名 SQLite 续传记录由维护者本地保管。[Lumina 官方 CLI](https://ai.byteplus.com/lumina/en/cli)

R01–R70 的参考片作者为「马里亚纳仇人（有课）」。R71 是用户另行提供的标准案例。离线包中的 `library/inputs/R71.png` 是原始品牌图，`library/media/R71.mp4` 是对应目标成片。
