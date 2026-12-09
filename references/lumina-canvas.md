# 将分镜放入 BytePlus Lumina

**网页画布**　进入画布，放入品牌素材及本次选中的参考文件。把 Skill 正文和简报交给 Canvas Agent。选择参考时可把时间码一并发给它，例如“观察 R04 的 16.6 秒和 21.8 秒，沿用从环境进入产品近景的变化”。本地相对路径只在解压后的素材库中有效。发送给网页画布时，实际附上相应的文件。[中文画布入口](https://ai.byteplus.com/lumina/zh/ai-canvas) · [English canvas](https://ai.byteplus.com/lumina/en/ai-canvas)

**通过已配置的 Lumina CLI 制作**　下列为官方技能包中的读取和检查命令。实际画布编号、节点编号来自当前项目。提交生成前按当前官方流程核对模型、生成参数和预计用量。[官方 CLI 与技能包入口](https://ai.byteplus.com/lumina/en/cli)

```sh
lumina canvas --canvas-id <canvas-id> get-draft --view graph
lumina canvas --canvas-id <canvas-id> get-draft --view detail --node-ids <node-id>
lumina canvas --canvas-id <canvas-id> get-node-content --node-ids <node-id>
```

- 首先确定模型和可用输入。参考图须经上传或复用已有资源后再绑定到节点。图像和视频生成可按镜号分支。在重试前读取已有任务状态，保留已成功的资源。
- 对单纯顺序预览，VideoCompose 可以组织片段和前端预览。需要精剪、独立音轨、字幕或可交付的视频资源时，按 VividCut 流程建立轨道，在时间线上明确每段的顺序、入点和剪入时长。
- 草稿交付时读回时间线并验证目标节点。交付成片时还要等待合成任务完成，取得视频资源并打开检查。保留实际返回的画布链接和导出文件位置。
