# Basalt 视频反推插件 · 安装与验收（DSH）

把本机 `D:\basalt-v073` 里的 Basalt（Qwen4-35B-A3B）**原生视频链路**做成 DSH 工具，模型只给视频路径，插件负责切片、调端点、校验 JSON、落盘报告。

工具四个：

| 工具 | 干什么 | 典型说法 |
|---|---|---|
| `video_reverse_prompt` | 视频反推：**H3 六字段提示词** + 镜头表 + 秒级时序编码 + 正向/负面/竖屏变体 | "把这条视频反推成 H3 提示词" |
| `video_plan_split` | 只算切片计划，不动磁盘 | "这条 3 分钟的怎么切" |
| `video_split` | 按计划真切片、分段落盘 | "切吧，每段 15 秒" |
| `video_ask` | 对视频定点提问，轻量 | "这视频里字幕写的什么" |

## 〇之一、超长视频先切片（v0.3.0 起）

单段预算 12,288 视觉 token，2fps 下约 31 秒，所以超过 30 秒不再"悄悄内部切片"，改成问一遍：

```
用户：反推 D:\片子.mp4（3 分 12 秒）
  → video_reverse_prompt 返回 need_split=true，念出计划：
    3 分 12 秒，按 30 秒切 7 段，存到 D:\片子_分段\
用户：切 15 秒的
  → video_split(..., segment_seconds=15, dry_run=false)
    真的切出 13 个 mp4（画面重编码、音频 aac），逐个报路径与大小
  → video_reverse_prompt(segment_dir="D:\片子_分段")
    13 段逐段反推 → 汇总 → H3提示词.txt
```

要不要问、问什么，都在 `config.ini` 的 `[split]` 里：`default_seconds`（默认 30）、`threshold_seconds`（默认 30，设 0 表示永远先问）。

分段文件名：`<片名>_第01段_00m00s-00m15s.mp4`，时间范围写在名字里，切完可以直接拿去别的工具用。

想绕过询问一口气跑完（用户明确说"不用问"时才用）：`video_reverse_prompt(path, auto_split=true)`，内部临时切片不落盘。

## 〇、H3 六字段输出（v0.2.0 起）

`format` 默认 `h3`，每份产出多一个 `H3提示词.txt`，可直接粘进 MiniMax H3：

```
subject_definitions:
<Subject 1> = 深灰色视频剪辑软件界面，含中上部预览窗口与下部时间轴面板…

summary:
无参考图，时长约7.57秒，单镜头，深色UI屏幕录制风格，教程品类…

retention_analysis:
n/a — 无参考图

detailed_description:
整体为深色模式屏幕录制风格…[Shot 1] 特写平视静止镜头，画面中心为…

overall_soundscape:
屏幕录制环境下无环境音…（未听音频，按画面推断）

non_diegetic_music:
无明显配乐…（未听音频，按画面推断）
```

这套模板来自你原来的逐帧技能 `D:\SKILL\MMH3\视频反推\SKILL.MD`（原文件未改）。区别是：那边靠 1fps 抽帧 + 逐批读图 + 人工确认，这边由 Qwen4 原生视频输入一次读完，再单跑一轮文字改写成 H3——省掉抽帧目录、批次计数和六步确认。

处理链是三段，不是一段：

1. 视频 → 结构化事实（镜头/时序/光线/文字，强约束 JSON，可校验）；
2. 事实 → H3 六字段（纯文字一轮，2~4 秒）；
3. 落盘 `H3提示词.txt` + `反推报告.md` + `反推报告.json`。

只有第 2 段失败时才用机械兜底（`h3Fallback`），并且把模型的原始回复写到 `out\_h3_raw.txt`，方便你看出是截断还是结构跑偏。

已修的三个坑（都是实测撞出来的真实问题，不是预防性设计）：

| 现象 | 原因 | 处理 |
|---|---|---|
| H3 改写报"JSON 解析失败" | 模型抄字幕时在 JSON 字符串里直接写英文双引号 | `repairQuotes` 按"引号后是否跟分隔符"判断内容还是闭合，转义掉内容里的 |
| 同上 | 字符串里写裸换行 | `escapeRawControl` 转义 |
| 字段结构不对 | `subject_definitions` 写成数组、`retention_analysis` 写成 hook/payoff 对象 | `normalizeH3` 压平成纯文本；提示词里明确只允许两种 retention 写法 |

---

## 一、已验证的事实（2026-12-15 实测）

| 项 | 结论 |
|---|---|
| 显卡 | RTX 5060 Ti 16 GB，sm_120，驱动 616.56 |
| Basalt | v0.7.3，`basalt.exe serve --config basalt_config.json` 冷启动 21.6 秒，19.6 GiB 权重（cuda0 11.8 GiB + ram 7.8 GiB） |
| 视频能力 | 启动日志 `video on, FFmpeg 8 (libavformat 62.19.101) from D:\basalt-v073\bin\avformat-62.dll` —— 不需要另装 FFmpeg 给引擎用 |
| 模型声明 | `/v1/models` 返回 `input_modalities: ["text","image","video"]`，模型 id 是 `Qwen4-35B-A3B` |
| 视频输入格式 | OpenAI 兼容：`{"type":"video_url","video_url":{"url":"<本机绝对路径>"},"fps":2}`，本机回环请求可直接读本地文件 |
| 速度 | 7.5 秒片子 4.8 秒出结果；48 秒片子切 2 段 + 汇总共 17.7 秒 |
| token | 7.5 秒 / 2fps ≈ 2,928 prompt token，折算单段最多约 63 帧 ≈ 31 秒，所以 `segment_seconds=30` 是安全上限 |

## 二、安装（已代做，重启 DSH 即生效）

```
dsh plugin --profile desktop add D:\DSH\basalt-video-plugin
```

这条命令已经把依赖写进 `C:\Users\admin\.dsh\profiles\desktop\package.json`，并自动把 `dsh-plugin-basalt-video`
加进了 `dsh.profile.bundles`。原文件备份在同目录 `package.json.bak-basalt`。

技能文件（让触发更稳，可选）已放到 `C:\Users\admin\.dsh\custom_skills\video-reverse-prompt.md`。

**重启 DSH** 后生效。验证：让模型列出工具，应有 `video_reverse_prompt` 和 `video_ask`；
或直接说"用 video_reverse_prompt 反推 D:\某个.mp4"。
插件每次加载会往 `D:\DSH\basalt-video-plugin\loaded.log` 写一行 `apply 执行`，可以确认它真被加载。

## 三、不进 DSH 也能测

```
node D:\DSH\basalt-video-plugin\test\reverse.mjs "C:\某个视频.mp4"
```

打印进度、报告路径和最终 JSON。要造一段"已知真值"的测试片：

```
pwsh -File D:\DSH\basalt-video-plugin\test\make-test-video.ps1
```

生成 12 秒片子：0-4s 白底红方块静止 → 4-8s 红方块从左向右匀速移动 → 8-12s 黑底黄方块静止。

## 四、参数（都在 `config.ini`，改完立即生效）

| 键 | 默认 | 说明 |
|---|---|---|
| `server.baseUrl` | `http://127.0.0.1:8080/v1` | 端口跟启动器一致；**不是** 8090 |
| `server.model` | `Qwen4-35B-A3B` | 必须等于 `/v1/models` 里的 id |
| `server.autostart` | `true` | 服务没跑时自动后台拉起；习惯用启动器的可改 `false` |
| `video.segment_seconds` | `30` | 单段秒数，卡 12,288 视觉 token 预算 |
| `video.fps` | `2` | 抽帧率；快速动作给 4 |
| `video.max_frames` | `60` | 单段帧数上限（4~768） |
| `request.reasoning_effort` | `none` | JSON 最稳最快；要更深时序推理改 `low`/`medium` |
| `request.retry_temperature` | `0.3` | JSON 不合格或 confidence<0.4 时重试温度 |
| `output.dir` | `D:\DSH\basalt-video-plugin\out` | 报告目录，每份一个子目录 |

## 五、报告里有什么

`H3提示词.txt`：六字段纯文本，直接粘 H3。
`反推报告.md` 七节：一、H3 六字段提示词｜二、镜头表（时间/景别/机位/运镜/主体/动作/强度/方向）｜三、时序编码｜四、视听与色彩｜五、正向提示词｜六、负面提示词｜七、9:16 竖屏变体；分段处理的还附分段原始结果。
`反推报告.json` 同内容的结构化版本，字段固定，可直接喂下游。

## 六、排错

| 现象 | 原因 / 处理 |
|---|---|
| 工具列表里没有 `video_reverse_prompt` | 没重启 DSH；或 `package.json` 的 bundles 里没有 `dsh-plugin-basalt-video`；查 `loaded.log` 有没有 `apply 执行` |
| 报"等待 Basalt 就绪超时" | 看启动器日志；显存被别的程序占了（MoE 专家要 11.8 GiB 显存 + 7.8 GiB 内存） |
| 报 `HTTP 400 ... video` | 启动模式没选「文字 + 图片 + 视频」，或日志是 `video off`（FFmpeg 没找到） |
| 静止画面被写成有动作 | 降 `fps` 到 1 或重跑；`reasoning_effort` 提到 `low` 也行 |
| JSON 老是不合法 | 保持 `reasoning_effort=none`，`max_tokens` 提到 2400 |
| 中文路径报错 | 插件走参数数组调用 ffmpeg，支持中文；若报错先确认文件真存在（`Test-Path`） |
| 报告里出现音乐/音效描述 | Basalt 不读音频，提示词模板里已禁止；出现即让模型用 `video_ask` 复核 |

## 七、和原任务规划说明的差异（重要）

原说明里有几处与真实环境不符，已按实测修正：

| 原说明 | 实际 |
|---|---|
| 装 `github:ARustamA/dsh-basalt-media` 插件，用它调视频 | 该插件在 DSH 0.2.1 装不上也不必装。DSH 原生只传 text+image，但插件可以直接把 `video_url` 发到 Basalt 的 OpenAI 端点，本插件就是干这个的，零外部依赖 |
| 端点 `http://127.0.0.1:8090/v1` | 实际是 `8080` |
| `basalt serve <pack> --vision dynamic` | 你的启动器已经通过 `basalt_config.json` 的 `"vision": "dynamic"` 生效，日志显示 `vision=gpu0`，不用改命令行 |
| 30 秒分段只是经验 | 有硬依据：12,288 token ÷ 约 195 token/帧 ≈ 63 帧，2fps 下就是 31 秒 |
| 需要 `--video-max-tokens` 才够用 | 默认 12,288 对 30 秒以内段落够用；要整段长视频一次进（如 3 分钟不切段）才需要把它调到 229376 并同时放大上下文，代价是显存与耗时 |

## 八、文件结构

```
D:\DSH\basalt-video-plugin\
├─ package.json          插件清单（声明为 bundle）
├─ cordis.patch.yml      bundle 把自己插进配置树
├─ config.ini            全部可调参数
├─ lib\index.js          注册四个工具：plan_split / split / reverse_prompt / ask
├─ lib\basalt.js         探测、计划、切片、调端点、JSON 修复校验、H3 改写、写报告
├─ SKILL.md              触发与质量红线（也复制到了 ~/.dsh/custom_skills）
├─ README-安装.md        本文件
├─ loaded.log            插件加载与调用诊断日志
├─ out\                  报告输出（含失败时的 _h3_raw.txt、_merge_raw.txt）
└─ test\
   ├─ reverse.mjs        命令行直测，第三个参数可给 h3 / json
   ├─ split-test.mjs     切片全流程：计划 → 拦超长 → 真切 → 分段反推
   ├─ smoke.mjs          只验视频链路通不通
   ├─ debug-h3.mjs       把 H3 那一步的原始回复打出来
   ├─ register-check.mjs 用桩件验证四个工具都能注册（不需要启动 DSH）
   └─ make-test-video.ps1 造已知真值的测试片
```

## 九、变更记录

- **0.3.0（2026-12-15）**：超长视频改为"先报计划、用户确认、再切片落盘"三段式。新增 `video_plan_split`、`video_split` 两个工具；`video_reverse_prompt` 增加 `segment_dir`（对切好的分段批量反推并汇总）与 `auto_split`（默认关）；新增 `[split]` 配置。修 `source` 变量在分段模式下未定义导致的崩溃；汇总调用的 token 上限从 2200 提到 4000（此前长片汇总会截断，落回机械拼接），失败时留 `out\_merge_raw.txt`。
- **0.2.0（2026-12-15）**：接入 H3 六字段输出（`format` 默认 `h3`），新增 `H3提示词.txt`；加到 JSON 修复三件套（裸换行 / 英文双引号 / 字段形状），H3 改写从"两轮都失败就兜底"降到实测一次成功；报告与 SKILL 同步改版。
- **0.1.0**：首版。原生视频链路打通，结构化反推 + 分段汇总 + 报告落盘。