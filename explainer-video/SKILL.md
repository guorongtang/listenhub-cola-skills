---
name: explainer-video
description: 把主题或参考资料做成旁白讲解 + 分页画面的解说视频。支持知识图解（info）与故事演绎（story），默认先出分页脚本供确认再渲染成片。用户说“做一条解说视频/讲解视频”“把文章/PDF/链接做成视频”“知识科普、概念拆解、案例讲解、品牌故事视频”时使用。不支持网页产品快切片（用 showcase-video）、可编辑 PPTX（用 PPT 能力）、双人播报、自定义页数/画幅/4K。 英文触发词：make an explainer video, turn this article/PDF/link into a narrated explainer, knowledge explainer, story explainer.
metadata:
  category: productivity
---

# explainer-video

用 Cola 内置的 `gen_explainer` 工具，把一段文字变成「旁白 + 分页画面」的解说视频。

核心节奏只有两步：**先出分页脚本给你确认，再渲染成片**。中间的脚本是你唯一能低成本修改的机会，跳过它等于把 credits 交给运气。

---

## 0. 先分流（走错方向就全错了）

| 用户要的 | 用什么 |
|---|---|
| 网页/产品快切片，要真实截图、0.5 秒一切 | 用 `showcase-video` skill，不要用本 skill |
| 可编辑的 PPTX 演示文稿 | 用 Cola 的 `pptx` skill / PPT 能力 |
| 主题讲解、知识科普、概念拆解、案例/品牌故事 | 用本 skill |
| 真人出镜、实拍、3D | 不支持，直接说明 |

判断依据是**交付物**，不是题材：要“能继续改的幻灯片文件”就走 PPT；要“能直接看的视频”才留在这里。

---

## 1. 默认值：少问，直接开工

新手最容易卡在参数上。默认这样定，只在必要时问一句：

- **语言**：跟随用户当前对话语言（`zh` 或 `en`）。
- **模式**：材料是案例、品牌故事、有情节的叙事 → `story`；其余一律 `info`。
- **音色**：一条视频只用 1 个 speaker。用户没偏好就自己选，不要列清单让用户挑。
- **确认**：把「语言 + 模式 + 大约花费」压成一句话确认，例如：
  > 我按中文、知识图解模式做，先出分页脚本给你看，确认后再渲染（费用主要在分页/配图阶段产生）。可以吗？

用户说“直接出成片”“不用确认了”，就跳过中间确认，但仍然要先把脚本写出来再调用——脚本本身就是 `content`。

---

## 2. 备料：工具只吃文字

`create_explainer` 的 `content` 只作为**纯文本**提交（内部提交形式是 `sources:[{type:"text"}]`；你只传 `content`，没有 `sources` 参数），**不接收 URL**，也不接收文件。所以先把用户的材料变成干净的文字：

| 材料 | 怎么取 |
|---|---|
| 网页/文章链接 | `web_fetch {url}`，拿返回的 markdown |
| PDF | 用 `pdf` skill（pdftotext / pypdf） |
| Word | 用 `docx` skill（pandoc 等） |
| 音频/录音 | `coli asr <音频文件>`，格式见 `coli asr --help` |
| 粘贴的文本 | 直接清洗：去页眉页脚、导航、重复段落 |

`web_fetch` 只接收 `{url}`，返回 markdown；登录墙、验证码、重 JS 页面它拿不到——这时请用户粘贴正文或换一份公开来源，不要硬编内容。

取完先做三件事：去掉与主题无关的段落；把关键数字和名词核对一遍；材料不足就补问，**不要编事实和数字**。

---

## 3. 写脚本：结构决定分页质量

不要把一个链接或一句“讲讲 XX”直接丢给工具。工具会按文本结构切页、按段落写旁白，**结构越清楚，分页越合理、旁白越像人话**。

按这个骨架写成一段连贯文本，作为 `content` 提交：

```
主题：<一句话说清要讲什么>

开场：<一个钩子——反常识结论、一个具体问题、或一个真实场景>

第一部分 <小标题>
<2–4 句，讲清一个点，可带一个例子或数字>

第二部分 <小标题>
...

第三部分 <小标题>
...

收尾：<一句可带走的结论，或一个行动建议>
```

要求：

- 3–6 个部分（实际页数由工具决定，可能更多）。少了撑不起分页，多了每页只剩一句话。
- 每部分只讲一个点，句子写给“耳朵”听：短句、少从句、少括号。
- 数字和专有名词原样保留，不要改写成“大约”“很多”。
- 总长控制在 600–1500 字（中文）。太短分页会空，太长旁白会赶。

---

## 4. 选模式

| 模式 | 适合 | 例子 |
|---|---|---|
| `info`（默认） | 科学原理、教程/操作步骤、概念拆解、产品介绍 | “解释什么是向量数据库” |
| `story` | 案例复盘、品牌故事、有起承转合的叙事 | “一家咖啡店如何靠会员体系翻身” |

判断方法：材料里有没有**人物、冲突、转折**。有就走 `story`，没有就走 `info`。不确定时用 `info`——它的结构更稳，不会硬编剧情。

---

## 5. 两步流程（金额确认后再动手）

`gen_explainer` 是 Cola 内置工具，**延迟加载**：先用 `tool_search` 搜 `gen_explainer`，再用 `tool_call` 调用。不需要用户配 API Key，也不是 MCP。

### 第一步：建分页脚本

先拿音色（只用 1 个，且要和语言匹配）：

```
tool_call {"name":"gen_explainer","arguments":{"action":"get_speakers","language":"zh"}}
```

从返回里挑一个 `speakerId`（字段名以实际返回为准），然后：

```
tool_call {"name":"gen_explainer","arguments":{
  "action":"create_explainer",
  "content":"<第 3 步写好的脚本>",
  "language":"zh",
  "explainer_mode":"info",
  "speakers":["<speakerId>"]
}}
```

规则：

- `speakers` 必须**恰好 1 个**。传 2 个会直接报错，没有双人播报模式。
- `content` 不能为空。
- 整条视频实测 10 页约 158–162 credits（2026-11-27 官方 app 实测 158，2026-11-26 CLI 实测 162；费用在分页/配图阶段扣除，页数越多越高，最终以应用内账单为准）。应用内其他入口若显示约 1,480 积分，不要拿来报价，以 `gen_explainer` 返回的 credits 为准。

调用后**不要立刻渲染**。把返回的 JSON 读一遍，向用户展示：

- 分页大纲 / 每页要点（字段名以实际返回为准，不要假设）
- 旁白脚本
- 预计花费（以应用内显示为准）

然后请用户确认。用户已经说过“直接出成片”的，可以跳过这轮确认。

### 第二步：渲染成片

渲染前先确认 episode id。它通常在返回 JSON 的 `data.episodeId`（兼容 `data.episode_id`，以实际返回为准），把它填进：

```
tool_call {"name":"gen_explainer","arguments":{
  "action":"generate_explainer_video",
  "episode_id":"<上一步返回的 episode_id>"
}}
```

渲染只认 `episode_id`，**不接受** prompt、content、语言或模式——想改内容必须回到第一步重建。计费出现在分页/配图阶段，渲染请求实测不再显示新扣费，以应用内账单为准。

如果渲染返回 `Episode in generate` / `code 26005`，或重复渲染返回 `Video in generate` / `code 26006`，说明分页配图或视频还在生成，不是失败：用 `check_status` 轮询到 `processStatus` 与 `videoStatus` 为 `success`，绝不要为此新建 episode。若第一次渲染已返回 success，只需轮询，不要再点第二次渲染；重复渲染会被 26006 拒绝，实测不重复扣费。

然后轮询：

```
tool_call {"name":"gen_explainer","arguments":{
  "action":"check_status",
  "episode_id":"<同一个 episode_id>",
  "wait":true,
  "timeout":300,
  "interval":10
}}
```

- 返回最终 JSON 且 `processStatus` 为 `success` / `completed` → 完成。
- 返回 `[PENDING]` → 还在处理，保留 `episode_id`，稍后再查，不要重建任务。
- 返回 `[ERROR]` → 先读原因：若是 `Episode in generate` / `26005`，按上面的重试规则处理；其他失败再告诉用户。

通常几分钟，页数/配图多时可能十几分钟；一次 `[PENDING]` 或 `Episode in generate` 不代表失败，按同一个 episode 继续等/重试。告诉用户在等，不要反复新建任务“催”它。

---

## 6. 交付

工具返回的是 **URL**（`videoUrl`、`audioUrl` 等），不是本地文件。

- **直接用返回的 URL**。不要用 `episodeId` 拼资源地址——实测 `videoUrl`/`audioUrl` 里的资源 id 和 `episodeId` 并不相同，拼出来的链接多半 404。
- 用户要文件时，用 `curl -L` 把 `videoUrl` 下载到输出目录（例如 `video.mp4`），再用一行 `MEDIA: <路径>` 交付。
- 同时可以保存：`script.md`（分页旁白）、`pages/`（返回了图片 URL 才存）、`audio.mp3`、封面、字幕——只有工具返回了才存。不要承诺工具没返回的文件。
- 先给一句说明讲的是什么，最后补一句：想改哪一页、哪句话，告诉我重做一版。

---

## 7. 这条工具做不到的事

提前说清，比做完再解释省时间：

- 没有原生“幻灯片”模式，画面是工具自动生成的分页图解。
- 不能指定页数，没有标题参数，没有画幅/4K/横竖屏选项。
- 不能只出图片、不出视频；也没有“只重做第 3 页”的开关。
- 只支持 `zh` / `en` 两种语言，只能 1 个 speaker。
- 不导出 PPTX，不生成可编辑的演示文件。
- 不支持真人、实拍、3D。

---

## 8. 故障处理

| 现象 | 处理 |
|---|---|
| `[PENDING]` | 正常。保留 `episode_id`，隔一会儿用 `check_status` 再查，别重建 |
| `Episode in generate` / `26005` | 分页配图还在生成。轮询到 `processStatus` 为 `success`，再用**同一个** `episode_id` 重试渲染；不要新建 episode |
| `[ERROR]` | 把错误原文和可能原因告诉用户；内容问题就改脚本重建 |
| 视频/音频链接 404 | 别用 `episodeId` 拼地址；用返回的 `videoUrl` / `audioUrl` 原值 |
| `speakers must contain exactly 1 item` | 只传一个 `speakerId`，且语言要匹配 |
| `content is required` | 脚本是空的，或者只放了链接 |
| 提示额度/付费失败 | 说明具体条件并停止，不要换工具反复重试 |
| 频率限制 | 等一会儿再试，不要连续快速调用 |
| `web_fetch` 拿不到内容 | 登录墙/验证码/重 JS。请用户粘贴正文或换公开来源 |
| 内容太薄、分页很空 | 补真实材料（数据、例子、背景），或缩短到 3 个部分 |
| 旁白像念稿 | 回第 3 步，把长句拆短，每段只讲一个点 |

---

## 9. 例子

**例 1｜链接转视频**

> 用户：把这个链接做成一条讲解视频 https://example.com/article

做法：`web_fetch` 取正文 → 清洗 → 按 4 个部分写脚本 → 一句话确认“中文、info、先看脚本” → `get_speakers` → `create_explainer` → 展示大纲和旁白 → 确认 → `generate_explainer_video` → `check_status wait:true` → 给链接。

**例 2｜直接要成片**

> 用户：讲讲光合作用，直接出成片，别问了

做法：按 `info` 写脚本（钩子 → 光反应 → 暗反应 → 为什么重要）→ 取音色 → `create_explainer` → 跳过确认直接 `generate_explainer_video` → 轮询 → 交付。仍然先把脚本写完整再调用。

**例 3｜走错方向**

> 用户：把我们官网做成视频，要有真实界面截图

做法：这是产品快切片，转 `showcase-video`，并说明本 skill 出的是分页图解，不会有真实页面截图。

---

## 10. 边界

- 只用 Cola 内置的 `gen_explainer`。不要安装或调用外部 ListenHub MCP/API、第三方 skill 包，也不要让用户自己去申请 key。
- 不要伪造返回字段：没见过的字段就去读 JSON，不要照抄本文示例。
- 不替用户编数字、案例和引用。材料里没有的，就让材料补上。
