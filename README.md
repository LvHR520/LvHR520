### 你好，我是 LvHR520

做 Windows 上的小工具，也用 AI 做要交出去的东西。

我更在意「能不能直接用」，而不是「功能有多少」——所以项目都往两个方向靠：**离线**、**零门槛**。

---

### 在做的项目

**[voice-f9](https://github.com/LvHR520/voice-f9)** — 按住 F9 说话的离线语音输入

在微信、Word、浏览器、IDE 里都能用。松开键，文字直接落进光标处。
纯 CPU 推理，不装 Python、不用显卡、不联网，模型 228 MB 内置在包里。

`中文 0.21 秒出字` · `免安装` · `MIT`

**[dsh-delivery-skills](https://github.com/LvHR520/dsh-delivery-skills)** — 把 AI 的交付变成有闸门的流水线

五个 DSH 技能：需求拷问 → 查前人 → 生产 → 脚本验收 → 复盘。
最后一步由 `acceptance.py` 的退出码判定，**不接受「我看过了没问题」这种自述**。

`需求拆决策树` · `脚本验收` · `MIT`

**[crlf-doctor](https://github.com/LvHR520/crlf-doctor)** — 修好那些双击才报错的 Windows 脚本

`.vbs` / `.ps1` / `.bat` 被改成 LF 换行时，编辑器里一切正常，双击那一刻才炸。一条命令查出来并修好。

`零依赖` · `CI 可用` · `MIT`

**[dsh-acceptance-gate](https://github.com/LvHR520/dsh-acceptance-gate)** — 交付前自动跑验收

一个 DSH 插件：要交付的文件落在工作区里，就先跑一遍验收脚本，退出码非 0 直接驳回并列出失败的断言。

`Quality Gate` · `DSH 插件` · `MIT`

---

### 我信的三件事

**离线优先。** 能在本机跑完的，不发给服务器。语音不出本机，模型不进云端。

**零门槛。** 「装个 Python 再 pip install」对普通人是天堑。能给 exe 就不给源码，能双击就不给命令行。

**闸门是脚本，不是判断。** 说「做完了」成本是零，验证一次要花时间——那就让脚本来说。

---

<sub>用 [DeepSeek Harness](https://github.com/deepseek-ai) 搭工作流，Windows 为主。</sub>