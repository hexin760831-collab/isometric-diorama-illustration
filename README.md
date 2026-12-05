# Isometric Diorama Illustration（全平台通用版）

一键将任意实景照片（建筑、庭院、露台、山景、海景、室内日常）转换为**极简等距微缩景观手绘插画**，自带暖米白留白背景、浮空地形/房间剖面底座和杂志风居中标题排版。

本版本为**全平台通用规范**，已移除特定平台的专属工具指令，可直接在 Gemini、ChatGPT 及其他支持参考图生图的 AI 平台上复用。

## 效果特点

- **浮空微缩切片**：自动剔除杂乱背景和天空，将主体提炼到一块干净的 3/4 等距地形/室内剖面底座上。
- **手绘杂志质感**：深棕细墨线勾边 + 低饱和度柔和扁平/水粉平涂上色，保留光影细节（如树影斑驳、丁达尔光束），告别塑料感 3D 渲染。
- **高级留白排版**：暖米白纸感底色（`#F8F6F0`），底部自动匹配居中衬线体大标题与副标题（支持自定义中英文、去编号或纯图无字）。
## 效果展示（原图 vs 插画）

| 实景原图 | 等距微缩插画效果 |
| :---: | :---: |
| <img src="./images/before_1.jpg" width="320" /> | <img src="./images/after_1.jpg" width="320" /> |
| <img src="./images/before_2.jpg" width="320" /> | <img src="./images/after_2.jpg" width="320" /> |
| <img src="./images/before_3.jpg" width="320" /> | <img src="./images/after_3.jpg" width="320" /> |
| <img src="./images/before_4.jpg" width="320" /> | <img src="./images/after_4.jpg" width="320" /> |
| <img src="./images/before_5.jpg" width="320" /> | <img src="./images/after_5.jpg" width="320" /> |
| <img src="./images/before_6.jpg" width="320" /> | <img src="./images/after_6.jpg" width="320" /> |

## 各平台使用方法

### 1. Gemini（推荐：安装为 Skill）
1. 将本包中的 `SKILL.md` 直接发送给 Gemini。
2. 发送指令：「帮我把这个保存成我的 skill」。
3. 以后上传任意照片，说：`用 isometric-diorama-illustration 处理这张图`（可附加“不要编号”“标题改成中文”等要求）。

### 2. ChatGPT（Custom GPT / Projects）
1. 打开 ChatGPT 的 **Explore GPTs -> Create**，或新建一个 **Project**。
2. 将 `SKILL.md` 中 `---` 下方的正文内容完整复制粘贴到 **Instructions（指令）** 栏，并确保开启图片生成功能。
3. 保存后，直接上传照片即可自动按规范出图。

### 3. Claude / Cursor / Codex 等支持 SKILL.md 的工具
- 将整个 `isometric-diorama-illustration` 文件夹放入对应工具的 skills 目录即可识别。
- **注意**：若当前环境未接入参考图生图工具，AI 会根据 `SKILL.md` 规范自动为你分析照片并输出一段可直接复制使用的完整生图提示词。

### 4. 豆包 / 即梦 / 可灵 / Midjourney 等国内及生图平台（零门槛）
- 无需安装任何文件，直接打开同目录下的 `PROMPT_小红书即贴即用版.txt`，上传原图后复制粘贴提示词即可出图。
