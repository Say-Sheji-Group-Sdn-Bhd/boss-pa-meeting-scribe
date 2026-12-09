# 会议记录 · Meeting Scribe
**把会议录音变成三样东西：校对过的逐字稿、一页看懂的会议图、带 AI 观察的摘要，全部在你自己的电脑上转录。**
**Turns a meeting recording into a corrected transcript, a one page visual canvas and a summary with AI insights, transcribed entirely on your own computer.**

> Saysheji Boss PA · boss-pa-meeting-scribe

## 中文
### 它帮你做什么
- 录音丢进文件夹，出来一份逐字稿，中英夹杂照原样保留，不会被翻译掉。
- 人名、公司名先问你，再由一个没看过过程的新 agent 从头检查一遍，名字错了不会一路错到摘要里。
- 一页 HTML 会议图，一眼看完决定、数字、分歧和风险。
- 摘要里的行动表分清楚：谁真的答应了、谁只是被交代、哪些只是建议。
- 累积几场会议之后，可以问它你自己的沟通习惯，每个结论都有原话作证。

### 适合谁 / 不适合谁
适合：常开会、想要会议纪要又不想把录音上传到云端的老板。
不适合：需要准确区分很多讲者的场合（讲者分离是可选功能，只在两个人、少重叠的录音上验证过）。

### 装之前要有
- Claude Code
- ffmpeg
- 约 1.5 到 3 GB 硬盘空间给 `large-v3` 模型
- Apple Silicon Mac：Homebrew（用 `whisperkit-cli`）
- Intel Mac、Windows、Linux：Python 3.9 以上（用 `faster-whisper`）；Windows 建议在 WSL 里跑
- 可选：PLAUD 录音机账号和 `@plaud-ai/cli`，由你自己 `plaud login`

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打命令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-meeting-scribe -a claude-code codex -y
```

第一次使用时，它会自动检测你的电脑、装好转录引擎、下载模型，再问你几个问题（输出放哪里、录音丢哪个文件夹、用什么语言），写进 `~/.config/meeting-transcripts/config.json`。

### 装好之后怎么开始
把录音放进你设定的文件夹，开一个新的 Claude Code session，说：

> 处理这个录音

已经有文字稿也可以说「处理 transcript」。想看自己的沟通模式，说「分析我的沟通模式」。

### 它不会做的事
- 录音、逐字稿和成品都不离开你的电脑；联网只用来下载模型和打开会议图时载入字体。
- 用 PLAUD 时只拿音频，不用它云端的转录，也不碰你的登入资料。
- 检查逐字稿的那个 agent 只报告，不直接改文件。
- 文件已经存在时，先问你才覆盖。
- 分析沟通模式时只看你自己，不评价其他与会者。
- 不会自己把会议交给别的 skill 去开任务，要你说 "file it" 才交。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。你的设定放在 skill 外面，更新不会洗掉。

技术细节看 `boss-pa-meeting-scribe/SKILL.md`

## English
### What it does for you
- Drop a recording in a folder and get a transcript back, with mixed languages kept exactly as spoken, never translated away.
- Names of people and companies are confirmed with you first, then a fresh agent that never saw the process rereads it, so a wrong name does not travel into the summary.
- A one page HTML canvas: decisions, numbers, tension and risk at a glance.
- An action table that separates who actually agreed, who was only handed something, and what was merely suggested.
- After a few meetings, ask about your own communication patterns, with every finding backed by quotes.

### Who it is for
For: owners who sit in many meetings and want notes without uploading recordings to the cloud.
Not for: meetings where many speakers must be told apart reliably (speaker separation is optional and only verified on clean two person audio).

### Before you install
- Claude Code
- ffmpeg
- About 1.5 to 3 GB of disk for the `large-v3` model
- Apple Silicon Mac: Homebrew (for `whisperkit-cli`)
- Intel Mac, Windows, Linux: Python 3.9 or newer (for `faster-whisper`); on Windows, WSL is recommended
- Optional: a PLAUD recorder account and `@plaud-ai/cli`, with `plaud login` run by you

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-meeting-scribe -a claude-code codex -y
```

The first time you use it, it detects your computer, installs the transcription engine, downloads the model, and asks a few questions (where output goes, which folder recordings land in, which languages), saved to `~/.config/meeting-transcripts/config.json`.

### Start using it
Put a recording in your drop folder, open a new Claude Code session and say:

> process my meeting recording

Already have a text transcript? Hand it over the same way. For your communication patterns, say "analyze my meetings".

### What it never does
- Your audio, transcript and results never leave your computer; the network is used only for model downloads and for loading fonts when you open the canvas.
- With PLAUD it takes the audio only, never PLAUD's cloud transcript, and never handles your login.
- The agent that checks the transcript only reports; it never edits the file.
- An existing file is overwritten only after it asks you.
- Pattern analysis looks only at you, never judges other participants.
- Never hands a meeting to another skill on its own; only when you say "file it".

### Updates
Update it together with your other Boss PA skills, using boss-pa-update. Your settings live outside the skill, so an update keeps them.

Technical detail: `boss-pa-meeting-scribe/SKILL.md`

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
