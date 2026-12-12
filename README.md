# 新中式潮玩萌物 · Trendy Toys Skills

用 Codex 做新中式潮玩动物定稿，再把同一张图交给即梦 AI，做成带鼓点和音效的 5 秒循环动画。发布包附一套柯基样例，包含首帧图、提示词和有声成片。

[下载完整 ZIP](https://github.com/uu525/trendy-toys-skills/releases/download/v1.0.0/trendy-toys-skills-v1.0.0.zip) · [查看发布页](https://github.com/uu525/trendy-toys-skills/releases/tag/v1.0.0)

## 下载和准备

在发布页的 **Assets** 下载 `trendy-toys-skills-v1.0.0.zip`，解压后打开 `README.md`。第一次可以直接用包里的柯基首帧和提示词，从即梦图生视频开始。

```text
codex/chinese-streetwear-toy/      Codex 生图 Skill
jimeng/                          即梦 AI 视频 Skill
examples/corgi/                  柯基首帧 JPG、提示词 TXT、有声 MP4
```

## 1. 在 Codex 生成定稿

1. 把解压后的 `codex/chinese-streetwear-toy` 文件夹路径交给 Codex，输入「请安装这个目录里的 Codex Skill」。手动安装可将整个文件夹复制到 `~/.agents/skills`。已有本地配置使用 `~/.codex/skills` 时可以沿用。
2. 在支持图像生成的 Codex 对话中，用 `$chinese-streetwear-toy` 调用 Skill。安装后可以新开对话确认是否识别。
3. 描述动物、动作、场景和画幅。确认四肢、眼神、表情和道具接触自然后，保存定稿。[Codex Skills 官方说明](https://developers.openai.com/codex/skills)

> 使用 $chinese-streetwear-toy 绘制一只小柯基。它站在微缩毛毡台上，一只爪扶着刺绣云纹的深蓝棒球帽，穿拼接马甲和撞色球鞋，戴黄铜五金和玉片流苏挎包。青柠绿和钴蓝背景，3:4 竖版，全身入镜。

![柯基实际定稿图，短绒、云纹帽和拼接马甲](https://github.com/uu525/trendy-toys-skills/releases/download/v1.0.0/trendy-toys-corgi.jpg)

## 2. 在即梦 AI 生成循环动画

1. 打开**图生视频**，将定稿上传为首帧。第一次可以直接用这张[柯基首帧](https://github.com/uu525/trendy-toys-skills/releases/download/v1.0.0/trendy-toys-corgi.jpg)，对应包里的 `examples/corgi/first-frame.jpg`。
2. 粘贴[柯基的完整视频提示词](examples/corgi/video-prompt.txt)，可先按 **5 秒、3:4** 试做。模型和音频选项以即梦面板为准。
3. 若账号提供自定义 Skill 导入入口，可以导入随包附带的[即梦视频 Skill](jimeng/潮玩小动物街舞循环动画-SKILL.md)，上传定稿并指定主动作。制作新角色时，也可把 Skill 文件和定稿交给 Codex，请它写一段可粘贴到即梦的动作提示词。

## 3. 看有声成片

柯基从扶帽起势，跟着鼓点迈步，最后回到扶帽动作。连播两遍，比较开头与结尾的机位、姿势和道具位置。生成效果会随输入图、模型和设置变化。

[看柯基的 5 秒有声 MP4](https://github.com/uu525/trendy-toys-skills/releases/download/v1.0.0/trendy-toys-corgi.mp4)
