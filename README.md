# Cola Skills：播客制作 & 解说视频

两个开箱即用的中文 skill：一个把素材做成一期播客，一个把素材做成解说视频。都只用 Cola 内置工具，不需要用户配置 API Key。

| Skill | 一句话 |
|---|---|
| `podcast-producer` | 主题、链接、PDF/Word、粘贴文本或录音 → 可收听的播客，支持单人、双人、辩论和先审稿后配音。 |
| `explainer-video` | 主题或资料 → 旁白 + 分页画面的解说视频，先出分页脚本确认，再渲染成片。 |

## 文件结构

```text
listenhub-cola-skills/
├── README.md
├── podcast-producer/SKILL.md
└── explainer-video/SKILL.md
```

## 安装到 Cola

以下命令都在项目根目录执行（即包含 `podcast-producer/` 和 `explainer-video/` 的目录）。

**方式一（推荐）：账户技能目录**

```bash
mkdir -p "$COLA_ACCOUNT_DIR/skills"
cp -R podcast-producer explainer-video "$COLA_ACCOUNT_DIR/skills/"
```

`COLA_ACCOUNT_DIR` 是账户目录，技能目录是它的 `skills/` 子目录；典型账户目录为 `~/.cola/accounts/<账号>/`，开发版为 `~/.cola-dev/accounts/<账号>/`。

**方式二：外部技能目录**

```bash
mkdir -p ~/.agents/skills
cp -R podcast-producer explainer-video ~/.agents/skills/
```

开发时想改完立即生效，用软链代替拷贝：

```bash
ln -sfn "$PWD/podcast-producer" ~/.agents/skills/podcast-producer
ln -sfn "$PWD/explainer-video" ~/.agents/skills/explainer-video
```

装好后不用重启：Cola 每轮都会重新扫描技能。到左侧栏「技能 → 已安装」确认两个 skill 已启用。如果没有本地导入按钮，拷贝或软链就是当前支持的方式。

技能库很大时（应用内会提示“已启用 150 个技能”），Cola 会把技能描述压缩掉、只留名字，自然语言触发会变得不稳定。这时用应用内的「帮我精简」或停用不用的技能。注意 `/podcast-producer` 不是注册的斜杠命令，技能页也只有启停、不能启动；直接用自然语言说“做一期播客 / 做一条解说视频”即可。

## 怎么用

- **链接 → 播客**：直接发链接，说“做成播客”。第一次用会先引导你选参数；已经说清或说“直接生成”就跳过。skill 会抓正文、选单人速听、确认一次费用后生成。
- **先审稿**：说“先出稿我改一下”。先只生成文字稿，确认或改完稿再合成音频。
- **PDF → 解说视频**：发 PDF 或链接，说“做成讲解视频”。先给你分页脚本和大纲，确认后渲染。
- **走错方向**：要网页产品快切片（真实截图、0.5 秒一切）用 `showcase-video`；要可编辑的演示文稿用 `pptx`。

## 新手引导（第一次用）

第一次用不用先研究参数：直接说“做一期播客”或“做一条解说视频”。需求不够具体时，skill 会先发一条消息，最多问三个问题，每个都带默认值；回“默认”就按推荐开工。真正花钱前会给一张参数卡，只确认一次。

- 播客可调：模式（速听/深度/双人/辩论）、主播（单人/双人 + 音色）、语言、流程（一键出片/先审稿）、素材入口、封面。
- 解说视频可调：模式（知识图解/故事）、旁白音色（1 个）、语言、流程（先看脚本/直接出片）、素材入口、内容结构。
- 不支持：声音克隆、片头音乐、上传发布、任意时长；解说视频的页数、画幅、4K、双人播报。

## 触发与不触发

**会触发**

- “做一期播客”“把这个链接/文章/PDF/录音做成播客”“双人对谈/辩论”“播客改稿、配音、封面”；英文 `make a podcast`。
- “做一条解说/讲解视频”“把文章/PDF/链接做成视频”“知识科普、概念拆解、案例或品牌故事”；英文 `make an explainer video`。

**不会触发（会说明并分流）**

- 要真实网页界面快切片 → `showcase-video`；要可编辑 PPTX → `pptx`。
- 要真人出镜、实拍、3D，或中文/英文以外的语言 → 不支持。
- 播客要声音克隆、片头音乐、上传发布；解说视频要指定页数、画幅、4K、双人播报 → 不支持。

## 费用与边界

| 项目 | 实测价 | 说明 |
|---|---|---|
| 播客（单人 + 速听） | 23–24 credits | 审稿流程分别调用文字稿和音频接口，可能分别计费。 |
| 解说视频（10 页） | 158–162 credits | 在分页脚本/出图阶段扣费，重试渲染未额外扣费。 |
| 播客封面 | 按图片生成计费 | 返回自带封面可直接用；要新封面才调 `gen_image`。 |

以上为 2026-11-26 / 11-27 生产实测。应用内「能力」页展示的是入口参考价，本 skill 走 `gen_podcast` / `gen_explainer`，以工具返回的 credits 为准（见上表实测）。实际扣费以应用内账单为准；花钱的步骤开始前会确认一次，说“直接生成”就跳过确认。

共同边界：只支持中英文；不支持声音克隆或固定个人音色；不替用户编事实和数字。解说视频没有页数、画幅、4K、幻灯片模式，也不导出 PPTX。

## 实跑记录

- 生产环境 Cola 1.6.4，账号 `<account-id>`（公开仓库已隐去），用户授权付费生成。2026-11-26 经 Cola CLI 驱动，prompt 指定读取 `~/.agents/skills/` 旧副本（当时报价仍是 170 积分）；2026-11-27 在官方桌面 app 里用自然语言触发，模型自行读取账户技能副本 `~/.cola/accounts/<id>/skills/`。两次都没有走外部 API。
- 播客（2026-11-27，官方 app，自然语言）：episode `6b0903c19f3e7286a2f35b89`，单人 + 速听 + 中文，扣 23 credits，成片 5 分 04 秒，音频 4.86 MB；返回 `audioUrl`、`subtitlesUrl` 和封面。生成约 2 分钟。2026-11-26 CLI 同配置：episode `6b07e143b39af6d92e9191a9`，24 credits，生成 88.6 秒。
- 解说视频（2026-11-27，官方 app，自然语言）：episode `6b0905f2b39af6d92ebb321f`，info + 中文，10 页，2 分 02 秒，2048×1152、H.264 + AAC，9.29 MB，扣 158 credits。第一次渲染返回 success 后视频仍在生成，第二次渲染被 `26006 Video in generate` 拒绝（同一 episode，无重复扣费），轮询到成功即出片。2026-11-26 CLI：episode `6b07e258096054d569ede928`，扣 162 credits，首次渲染 26005 后同 episode 重试成功。
- 产物：2026-11-27 解说视频在 `~/cola/coding-cola/project-20261127-122323-87edecf6/`（`video.mp4`、`pages/page-01..10.webp`、`audio.mp3`、`cover.webp`、`script.md`）；播客 `transcript.md` 在 `~/cola/coding-cola/project-20260731-102442-99d33d16/`。2026-11-26 归档在 `~/cola/outputs/why-cats-love-boxes-{podcast,explainer}/`。以上产物未入库，仓库只含 skill 文档。
- 两个 `SKILL.md` 已同步实测价（播客 23–24 credits、解说 158–162 credits）和 26005/26006 重试说明。

## 测试记录

- 本任务未写入参考仓库；测试用独立克隆 `24a190a8`（origin/main，2026-11-26）。参考仓库的 `main` 仍为 `374de127`；期间仓库里另有一个本地分支 `chore/remove-skill-hub-campaign-line` 的 3 个人工提交（skill-download 文案，与本任务无关），工作区干净。
- Cola SDK 加载器 `loadSkillsFromDir` 接受两个 skill：`ok:true`，`diagnostics:[]`，`problems:[]`，退出码 0（测试产物在项目上级目录 `../cola-skill-test/`）。
- 附加测试：`inventory.test.ts` 与 `explicit-skills.test.ts` 共 2 个测试文件 / 14 个测试通过，退出码 0。
- Cola 实际广告管线 `listAdvertisedSkills` 返回 `advertised=2`，`podcast-producer` 与 `explainer-video` 均 `disableModelInvocation=false`（模型可见），退出码 0。
- 2026-11-27 官方 app 自然语言验收：新会话只说“做一期播客”/“做一条解说视频”，模型均自行读取账户技能副本并完成生成；`/skill:` 与 `/podcast-producer` 在 1.6.4 均不展开，技能页只能启停、不能启动。

## 约束

- 只用 Cola 内置工具与已有 skill。
- 不安装、不调用外部 ListenHub MCP/API，不使用 `marswaveai/skills`，不依赖 `.listenhub` 缓存。
- 不需要用户申请或填写 API Key；遇到权限、额度问题会说明并停止。
