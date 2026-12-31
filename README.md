### 你好，我是 LvHR520

做 Windows 上的小工具，也用 AI 做要交出去的东西。

> Hi, I'm LvHR520. I build small, zero-dependency tools for Windows and GitHub workflows.
> Everything below is MIT-licensed and installable in one command.

我更在意「能不能直接用」，而不是「功能有多少」——所以项目都往两个方向靠：**离线**、**零门槛**。

---

### 工具

| 项目 | 一句话 | 适合谁 |
|---|---|---|
| [term2gif](https://github.com/LvHR520/term2gif) | 把一条命令的真实输出渲染成终端风格 GIF，不录屏、不装 ffmpeg | 写 README 演示的人 |
| [mdlink-check](https://github.com/LvHR520/mdlink-check) | 离线检查 Markdown 链接、图片和中文标题锚点，找出文件名大小写错误 | 维护 README 和文档的人 |
| [mdlint-cn](https://github.com/LvHR520/mdlint-cn) | 中文 Markdown 排版检查：中英文间缺空格、半角标点，5 条规则 4 条可自动修 | 写中文 README / 文档的人 |
| [release-audit](https://github.com/LvHR520/release-audit) | 把 Release 的 zip 拉下来解压实跑，证明陌生人拿到能用 | 发版的人 |
| [repo-preflight](https://github.com/LvHR520/repo-preflight) | 发布前自检：本机路径、令牌、README 死链、装不起来的包 | 发版的人 |
| [dl-time](https://github.com/LvHR520/dl-time) | 发布前算清各线路下载耗时，超 5 分钟退出码 1 | 要算下载时间的人 |
| [crlf-doctor](https://github.com/LvHR520/crlf-doctor) | 修好那些双击才报错的 Windows 脚本（LF 换行） | Windows 脚本作者 |
| [clip2md](https://github.com/LvHR520/clip2md) | 网页 HTML 转干净 Markdown，剪贴板 / 文件 / 管道三路输入 | 往笔记里粘网页的人 |
| [skill-lint](https://github.com/LvHR520/skill-lint) | 检查 SKILL.md 文件头：description 写错等于技能不存在 | 写 agent 技能的人 |

### AI 交付工作流

| 项目 | 一句话 | 适合谁 |
|---|---|---|
| [dsh-delivery-skills](https://github.com/LvHR520/dsh-delivery-skills) | 需求拷问 → 查前人 → 生产 → 脚本验收 → 复盘，五个 DSH 技能 | 用 DSH 的人 |
| [dsh-acceptance-gate](https://github.com/LvHR520/dsh-acceptance-gate) | 交付前自动跑验收，退出码非 0 直接驳回 | 用 DSH 的人 |

### 语音

| 项目 | 一句话 | 适合谁 |
|---|---|---|
| [voice-f9](https://github.com/LvHR520/voice-f9) | 按住 F9 说话的离线语音输入，纯 CPU，228 MB 内置模型 | Windows 想离线听写的人 |

### 精选

**[voice-f9](https://github.com/LvHR520/voice-f9)** — 按住 F9 说话，松开就上屏

在微信、Word、浏览器、IDE 里都能用。纯 CPU 推理，不装 Python、不用显卡、不联网。

`中文 0.21 秒出字` · `免安装` · `MIT`

**[dsh-delivery-skills](https://github.com/LvHR520/dsh-delivery-skills)** — 把 AI 的交付变成有闸门的流水线

五个 DSH 技能：需求拷问 → 查前人 → 生产 → 脚本验收 → 复盘。
最后一步由 `acceptance.py` 的退出码判定，**不接受「我看过了没问题」这种自述**。

`需求拆决策树` · `脚本验收` · `MIT`

**[mdlint-cn](https://github.com/LvHR520/mdlint-cn)** — 中文 Markdown 排版检查

「用`npm run`装好后,直接运行」这类问题肉眼扫不出来，现有 markdownlint 只管英文规则。
一条命令列出来，能修的一次改好。

`零依赖` · `CI 可用` · `MIT`

---

### 我信的三件事

**离线优先。** 能在本机跑完的，不发给服务器。语音不出本机，模型不进云端。

**零门槛。** 「装个 Python 再 pip install」对普通人是天堑。能给 exe 就不给源码，能双击就不给命令行。

**闸门是脚本，不是判断。** 说「做完了」成本是零，验证一次要花时间——那就让脚本来说。

---

<sub>用 [DeepSeek Harness](https://github.com/deepseek-ai) 搭工作流，Windows 为主。</sub>
