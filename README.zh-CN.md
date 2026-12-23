# 在 ComfyUI 里用 Seedance 2.5、Seedream 和 Nano Banana（HaryAI）

[English](README.md)

**已由 [comfyui-haryai](https://github.com/haryai-com/comfyui-haryai) 取代**：同样的视频和图片节点，另外加了 DeepSeek 对话节点，统一用 HaryAI 的名字。这个包可以继续用，新安装请用 comfyui-haryai（两个可以同时安装）。

通过 [HaryAI](https://haryai.com/zh/seedance-2-5-comfyui?utm_source=github&utm_medium=readme&utm_campaign=seedance-comfyui) 在 ComfyUI 里调用字节的视频模型 Seedance 2.5，以及图片模型 Seedream 5.5 和 Nano Banana。Seedance 2.5 是 BytePlus 官方价 88 折，Seedream 8 折，Nano Banana 95 折。不用开 BytePlus 或 Google 账号，也不扣 Comfy 的积分，费用从你的 HaryAI 余额扣。ComfyUI 自带的 Seedance 节点按官方价的约 1.4 倍扣 Comfy 积分，同一个模型（Seedance 2.5 Unlocked）在这里便宜 34%。

**Seedance 2.5 (HaryAI)**，在 HaryAI/video 分类下：

- 文生视频
- 用首帧做图生视频，可以再加一张尾帧
- 参考图保持同一个角色或同一件商品（最多 30 张，Flash 10 张）
- 参考视频：照着它的动作、运镜或风格生成，也可以改视频或往后续写（最多接 3 个，合计不超过 30 秒）
- 参考音频：照着音乐或人声生成（最多接 3 个，合计不超过 30 秒）
- 生成声音，台词配音并对口型
- 草稿模式：先按 480p 的价格出一版 480p 草稿，满意的那版再出 1080p 成片（Seedance 2.5 有，Flash 没有）
- 输出标准的 VIDEO（节点上直接预览）、任务 id，以及成片最后一帧的 IMAGE，可以接到下一段的首帧上接着拍

**Seedance 2.5 Draft to Final (HaryAI)** 用草稿的任务 id 出 1080p 成片，沿用草稿的提示词、参考素材、时长和画面比例。

**Seedream / Nano Banana (HaryAI)**，在 HaryAI/image 分类下：

- Seedream 5.5、Nano Banana 3、Nano Banana 2.1、Nano Banana 2
- 文生图，也可以放参考图或要修改的图（最多 14 张，Seedream 最多 10 张）
- 输出标准的 IMAGE

## 安装

在 ComfyUI Manager 里选 **Install via Git URL**，填 `https://github.com/haryai-com/seedance-comfyui`。或者：

```sh
cd ComfyUI/custom_nodes
git clone https://github.com/haryai-com/seedance-comfyui
```

不需要额外安装 Python 包。装好后重启 ComfyUI。

## 示例工作流

在 ComfyUI 里打开 **Workflow → Browse Templates**，选 **seedance-comfyui**，里面有：用 Flash 出 480p 文生视频、用首帧做图生视频、用参考图保持角色一致、先出草稿再出 1080p 成片，以及用上一段的最后一帧接着拍。运行前先填写 `api_key`。

## Key

在 [HaryAI 账户页](https://haryai.com/zh/dashboard?utm_source=github&utm_medium=readme&utm_campaign=seedance-comfyui) 复制 key，填进节点的 `api_key`。key 会存进工作流文件，分享工作流之前记得清空。

## 视频节点的输入

| 输入 | 作用 |
|---|---|
| prompt | 主体、动作、镜头、光线、风格。台词写在引号里，并打开 generate_audio |
| model | Seedance 2.5，打草稿可以用更便宜的 Seedance 2.5 Flash |
| resolution | 480p、720p、1080p（Flash 只有 480p 和 720p） |
| ratio | 16:9、9:16、1:1、4:3、3:4、21:9 |
| duration | 4 到 30 秒 |
| generate_audio | 生成声音和台词 |
| seed | 输入不变但想重新生成时改一下。不改的话 ComfyUI 会直接用缓存的结果。不会传给模型 |
| first_frame、last_frame | 图生视频 |
| reference_images | 一批最多 30 张图（Flash 10 张），不能和首尾帧一起用 |
| reference_video_1 到 3 | 要照着做、或者要修改、续写的视频：每段至少 2 秒、至少 480p，合计不超过 30 秒。参考视频的秒数按输入计费 |
| reference_audio_1 到 3 | 音乐或人声：每段至少 2 秒，合计不超过 30 秒 |
| draft | 只有 Seedance 2.5 有：不管 resolution 选什么，都出 480p 草稿。把 task_id 接到 Draft to Final 节点就能出 1080p |

在提示词里用 图片1、视频1、音频1 指代参考素材。成片也会存到 `ComfyUI/output/haryai/<任务 id>.mp4`。

## 图片节点的输入

| 输入 | 作用 |
|---|---|
| prompt | 要画什么，或者要把图改成什么样。引用参考图时写 Image 1、Image 2 |
| model | Seedream 5.5、Nano Banana 3、Nano Banana 2.1、Nano Banana 2 |
| size | Seedream：1K、1.5K、2K。Nano Banana：1K、2K、4K |
| ratio | 1:1、3:4、4:3、9:16、16:9、2:3、3:2、21:9 |
| count | 1 到 4 张（Seedream；Nano Banana 每次一张） |
| images | 参考图或要修改的图，一批最多 14 张（Seedream 最多 10 张） |

## 费用

从 HaryAI 余额扣费。视频按秒：Seedance 2.5 720p 每秒 $0.203，Seedance 2.5 Flash 480p 每秒 $0.059。图片：Seedream 5.5 1K 每张 $0.016，Nano Banana 3 1K 每张 $0.0319。失败或审核没过的请求不扣费。全部价格见 [价格页](https://haryai.com/zh/pricing?utm_source=github&utm_medium=readme&utm_campaign=seedance-comfyui)。

## 相关

- [seedance-2.5-api](https://github.com/haryai-com/seedance-2.5-api)：接口本身、curl 示例和常见问题
- [seedance-skill](https://github.com/haryai-com/seedance-skill)：Claude Code 和 Codex 用的 Seedance 2.5 skill
- [n8n-nodes-haryai](https://github.com/haryai-com/n8n-nodes-haryai)：在 n8n 里用（npm 包 `n8n-nodes-haryai`）
- [nano-banana-api](https://github.com/haryai-com/nano-banana-api)：用 OpenAI 图片接口或 Gemini 原生格式调 Nano Banana 3、2.1 和 2
- 接口文档：[docs/video.md](https://haryai.com/docs/video.md)、[docs/image.md](https://haryai.com/docs/image.md)

MIT 许可。价格截至 2026-12-23。
