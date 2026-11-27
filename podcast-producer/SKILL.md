---
name: podcast-producer
description: 把主题、网页链接、PDF/Word、粘贴文本或本地音频，做成一期可收听的播客。支持单人讲解、双人对谈、辩论，速听/深度模式，先审稿再配音或一键出片，并可生成封面。用户说“做一期播客”“把这个链接/文章/文件/录音做成播客”“生成双人对谈/播客节目”“播客改稿/配音/封面”时使用。基于 Cola 内置 gen_podcast，仅支持中英文与现有音色。 英文触发词：make a podcast, turn this article/link/PDF/recording into a podcast, two-host podcast, podcast script review, podcast cover art.
metadata:
  category: productivity
---

# podcast-producer

把用户手里的东西变成一期能直接听的播客。默认单人讲解、速听模式、用户当前语言；只有用户明确要双人或辩论时才加人。

生成用 Cola 内置的 `gen_podcast`。它是延迟加载工具：先用 `tool_search` 搜 `gen_podcast`，再用 `tool_call` 调用。不需要用户配置 API Key，也不是外部服务。

生成通常 1–3 分钟，成片通常 3–5 分钟（2026-11-27 官方 app 实测：单人 + 速听，生成约 2 分钟，成片 5 分 04 秒）。播客是付费生成，实际扣费以应用内显示为准（实测：单人 + 速听 23–24 credits；深度、双人、辩论会更高）。应用内其他入口若显示约 170 积分，不要拿来报价，以 `gen_podcast` 返回的 credits 为准。审稿流程会分别调用文字稿和音频接口，可能分别计费。花钱的步骤开始前确认一次即可，不要反复追问。

---

## 1. 先定默认值，只确认一次

大多数请求用这套默认值就能开工：

- **模式**：`quick`（速听，信息密度高、时长短）
- **主播**：单人，从 `get_speakers` 里挑一个与语言匹配的音色
- **语言**：跟随用户说话的语言；中文用 `zh`，英文用 `en`
- **流程**：一键出片；用户说“先看稿”“我要改稿”时才走审稿流程

如果用户没有特别说明，用一句话把选择打包确认，例如：

> 我按「单人讲解 + 速听 + 中文」来做，具体积分以应用内结算为准，可以吗？

一次问清模式、主播、语言、积分四件事，不要拆成四轮。用户已经说“直接生成”“不用确认”“你看着办”时，跳过这句直接做；后台或无人值守任务也按默认值直接做。

用户中途改主意很正常：改模式或主播要重新生成，可能再次计费，先说明再动手。

---

## 2. 素材怎么进来

先判断用户给的是什么，再选对应入口。不要把所有东西都硬塞进 `query`。

| 素材 | 做法 | 注意 |
|---|---|---|
| 主题、观点、粘贴的文本 | 直接放进 `query`；长文放 `source_texts` | `query` 不能为空，写成一句明确的话题或角度 |
| 网页、公众号、YouTube、Bilibili、X 链接 | 先 `web_fetch {"url":"…"}` 取正文 | 取不到正文再走下面的兜底 |
| PDF | 用 pdf skill 抽文字（`pdftotext` 或 pypdf） | 扫描件没有文字层时先说明，请用户给文字版 |
| Word（.docx） | 用 docx skill 或 pandoc 转成文本 | 表格和脚注可忽略，保留正文 |
| 本地音频、录音 | 先 `coli asr <音频文件>` 转写 | 只支持 asr 子命令，格式以 `coli asr --help` 为准 |
| 录屏、视频 | 能抽出音轨就先抽音频再走 `coli asr` | 抽不出音轨就直说暂不支持视频输入 |

`web_fetch` 只接受 `{"url": "…"}`，返回标题、描述和正文。它登不了录、过不了验证码、也跑不了重前端页面。抓取失败时按顺序兜底：

1. 请用户把正文粘过来，或上传 PDF/Word；
2. 用户坚持用链接时，把链接放进 `source_urls` 交给生成端再试一次；
3. 都不行就说明原因，换一个能拿到的素材，不要编内容。

拿到长文后先压缩：给生成端一段 300–800 字的摘要 + 3–5 个关键事实，比原样丢三万字体感好得多。数字和结论保留出处，别改写事实。

---

## 3. 参数与默认值

`gen_podcast` 的可用参数不多，别自造字段。

| 参数 | 默认 | 可选值 / 说明 |
|---|---|---|
| `action` | 必填 | `create_podcast`、`create_podcast_text`、`create_podcast_audio`、`get_speakers`、`check_status` |
| `query` | 必填（创建类） | 话题或内容，不能为空；没有 title 参数，标题由内容生成，所以把想要的角度写进这里 |
| `podcast_mode` | `quick` | `quick` 速听、`deep` 深度、`debate` 辩论 |
| `speakers` | 1 个 | 1–2 个音色 ID；`debate` 必须正好 2 个 |
| `language` | `zh` | 只有 `zh` 和 `en` |
| `source_urls` / `source_texts` | 无 | 参考链接数组 / 参考文本数组 |
| `scripts` | 无 | 仅 `create_podcast_audio` 用，元素是 `{content, speaker_id}` |
| `episode_id` | 无 | `create_podcast_audio` 和 `check_status` 必填 |
| `wait` / `max_polls` / `timeout` / `interval` | `false` / 30 / 300 秒 / 10 秒 | 轮询行为，一般用默认值 |

主播规则很简单：

- 单人讲解 → `speakers` 放 1 个；
- 双人对谈 → `quick` 或 `deep` 配 2 个；
- 辩论 → `debate` 且必须正好 2 个，多一个少一个都会报错。

音色必须来自 `get_speakers`，不能自己编 ID，也不支持克隆或固定某个真人声音：

```text
tool_call {"name":"gen_podcast","arguments":{"action":"get_speakers","language":"zh"}}
```

返回里挑一个和节目气质相符的；用户没指定就别让人一个个试听，直接选第一个合适的并说明。

---

## 4. 两条生成路径

### A. 一键出片（默认）

适合“做成播客就行”的用户。一次创建，随后轮询到完成。

```text
tool_call {"name":"gen_podcast","arguments":{
  "action":"create_podcast",
  "query":"为什么睡眠不足会让人更容易发胖",
  "language":"zh",
  "podcast_mode":"quick",
  "speakers":["<speaker_id>"],
  "source_texts":["<可选：整理后的资料摘要>"]
}}
```

返回 JSON 里会有 episode id 和初始状态。把 id 读出来（字段名以实际返回为准），然后等结果：

```text
tool_call {"name":"gen_podcast","arguments":{
  "action":"check_status",
  "episode_id":"<上一步的 episode id>",
  "wait":true
}}
```

`wait:true` 会一直轮询到成功、失败或超时（默认最多 300 秒）。一般不重复发起第二次长轮询，避免把对话拖住。

### B. 先审稿再配音

用户想控制内容、要改措辞、或做品牌内容时走这条。先只生成文字稿，暂不生成音频（文字稿和音频都会走计费，以应用内实际显示为准）。

```text
tool_call {"name":"gen_podcast","arguments":{
  "action":"create_podcast_text",
  "query":"<话题或角度>",
  "language":"zh",
  "podcast_mode":"deep",
  "speakers":["<host_id>","<guest_id>"],
  "source_urls":["<可选>"]
}}
```

返回里有文字稿和 episode id。**把稿子完整给用户看，然后停下来等确认**——这是审稿流程存在的唯一理由，提前配音等于让用户为没看过的内容付钱。

用户要改时，把修改后的每句话连同说话人一起传回去，`speaker_id` 必须用前面选定的真实 ID：

```text
tool_call {"name":"gen_podcast","arguments":{
  "action":"create_podcast_audio",
  "episode_id":"<审稿那一步的 episode id>",
  "scripts":[
    {"content":"开场：今天聊一个反直觉的结论。","speaker_id":"<host_id>"},
    {"content":"先说数据，睡眠少于六小时的人……","speaker_id":"<guest_id>"}
  ]
}}
```

用户说“就这样，配音吧”时，`scripts` 可以省略，直接沿用已生成的稿子：

```text
tool_call {"name":"gen_podcast","arguments":{
  "action":"create_podcast_audio",
  "episode_id":"<同一个 episode id>"
}}
```

生成音频同样会走计费，开始前确认一次。之后用同一个 episode id `check_status` 拿音频。

---

## 5. 状态、等待和失败

`check_status` 的三种结果要分清：

- 返回完整 JSON 且 `data.processStatus` 是 `success` 或 `completed`：完成，进入交付。
- 在 `wait:true` 轮询超时后返回 `[PENDING]`：还在生成。保留 episode id，告诉用户大概还要一两分钟，不要连续重试，也不要新建一期。
- 返回 `[ERROR]`：失败了。把返回里的原因转述给用户，不要盲目重试；积分和权限问题按第 7 节处理。

典型耗时通常 1–3 分钟（2026-11-27 官方 app 实测约 2 分钟）。用户催的时候给状态和剩余预期，不要谎报完成。生成中断（比如对话被关掉）时，只要还记得 episode id 就能继续查，不必重做。

---

## 6. 交付什么

完成后从最终 JSON 取媒体地址：一律使用返回里的 `data.audioUrl`、`data.subtitlesUrl`、`data.cover`；**不要用 episode id 拼资源地址**——实测音频 URL 里的 id 可能与 `episodeId` 不同。当前工具不会把播客音频自动存成本地文件，所以给可点击的在线链接，不要伪造本地路径。

一期完整的交付包含：

- **音频**：在线播放链接，这是主角（若未来返回了本地文件，再用 `MEDIA: <绝对路径>` 交付）；
- **文字稿（`scripts`）**：如果返回 `scripts`，按每段一行保存为 `transcript.md`（有说话人就标上）；`sourceProcessResult.content` 是原始素材，不是口播稿，别当稿子交付。没返回 `scripts` 就不要承诺有口播稿；
- **字幕与封面**：如果返回 `subtitlesUrl`（SRT）/ `cover`，一并给出；没有就说明没有。
- **新封面（可选）**：返回的 `cover` 可能是横图（实测 1600×800），不要当成平台就绪的方封面；需要 1:1 时用 `gen_image` 另生成（计费，先确认）。

封面示例（`gen_image` 是常驻工具，直接调用，不要包进 `tool_call`；生成图片同样计费，先确认）：

```text
gen_image {"action":"generate_image",
  "prompt":"播客封面，主题是睡眠与体重，深蓝夜色背景，简洁大字标题，现代编辑风格，无多余文字",
  "ratio":"1:1",
  "size":"2K",
  "filename":"podcast-cover-sleep"}
```

最后用两三句话说明：这期讲了什么、多长、哪里能听。不要报参数细节。

---

## 7. 故障处理

| 现象 | 处理 |
|---|---|
| `[PENDING]` 超时 | 保留 episode id，告诉用户仍在生成；稍后再查一次，别新建任务 |
| `[ERROR]` | 转述失败原因；内容违规就调整话题或素材，权限/积分问题就停下说明 |
| 429 / 限流 | 明确说被限流，等一会儿再查；不要连续猛刷 |
| 没有权限或积分不足 | 说明具体条件并停止，不换工具硬凑，不重复扣费尝试 |
| `web_fetch` 打不开 | 请用户粘贴正文或上传文件；仍要用链接就放进 `source_urls` 再试 |
| 音色 ID 报错 | 重新 `get_speakers`，只使用返回列表里的 ID |
| 辩论模式报主播数量错 | `debate` 必须正好 2 个主播；不是辩论就改回 `quick`/`deep` |

不要为了“绕过”失败去调用外部接口、装第三方包或伪造返回。做不到就诚实说明。

---

## 8. 对话示例

**示例一：只给了一个链接**

> 用户：这个链接能做成播客吗？https://example.com/article

> 助手：可以。我先抓一下正文——按「单人 + 速听 + 中文」做，具体积分以应用内结算为准，OK 吗？
> （确认后 `web_fetch` → `get_speakers` → `create_podcast` → `check_status`）

**示例二：要双人对谈**

> 用户：帮我做一期双人对谈，聊远程办公的利弊，别太长。

> 助手：好，两位主播、速听模式、中文，具体积分以应用内结算为准。我直接开工，好了发你音频和提纲。

**示例三：想先看稿**

> 用户：先出稿子我改一下，别急着配音。

> 助手：明白，先只生成文字稿，先不出音频。稿子出来我发你，你改完我再合成。
> （`create_podcast_text` → 展示稿件 → 等确认 → `create_podcast_audio`）

**示例四：给了会议录音**

> 用户：把这个会录音做成播客摘要。

> 助手：我先把录音转成文字，再整理成 5 分钟的单人讲解。播客生成是付费的，具体积分以应用内结算为准，可以吗？

---

## 9. 边界，讲清楚就好

- 只支持中文和英文；其他语言直接说明不支持。
- 音色只能从现有列表里选，**不支持声音克隆、固定个人音色**。
- 没有标题参数：标题由内容生成，想要特定标题角度就写进 `query`。
- 不能直接传音频文件：本地录音必须先转写成文字。
- 没有片头片尾、背景音乐、音效、环境声的精细控制，别承诺“加个片头音乐”。
- 不做发布和分发：只交付音频和文字，不上传播客平台、不生成 RSS。
- 只用 Cola 内置的 `gen_podcast`、已有 skill（pdf、docx、coli）和常驻工具 `gen_image`。不要安装或调用外部 ListenHub 接口、第三方技能包或任何额外服务；用户要求时说明当前能力边界。

内容上守住两条：事实来自用户给的素材，不编数字和引语；涉及医疗、法律、投资等敏感话题时，在节目里保留“仅供参考”的边界，不把生成内容说成专业结论。
