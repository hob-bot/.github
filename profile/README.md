<div align="center">

<img src="https://raw.githubusercontent.com/hob-bot/hob-bot/main/web/public/icons/icon-192.png" width="88" alt="Hob's pixel flame icon">

# Hob Bot

**Leave it to Hob.**

A team of AI assistants that finishes the work you hand over. It runs long jobs in the background,<br>
uses a real browser and your own computers, and asks you when a decision is yours to make.

[Website](https://hob-bot.com/en/) · [Hosted service](https://app.hob-bot.com) · [Self-hosting](https://hob-bot.com/en/self-host/) · [Changelog](https://hob-bot.com/en/changelog/) · [X](https://x.com/hob_bot) · [WeChat group](https://github.com/hob-bot/hob-bot/issues/69) · [中文](#中文)

<img src="https://raw.githubusercontent.com/hob-bot/hob-bot/main/docs/screenshots/en/assistant.webp" width="840" alt="The main assistant hands a request to a background job, and the result comes back into the chat">

</div>

## What Hob does

- **Works in the background.** Small things are handled on the spot. Longer work becomes a job you can follow step by step, stop or add to, and the result comes back into the conversation.
- **Uses a browser you can watch.** Assistants get a cloud desktop with a real browser. See what they do as it happens, and take over whenever you like.
- **Works on your own computers.** Connect a Mac, Windows or Linux machine with one command. On macOS and Linux, coding jobs can go to Claude Code, Codex, Antigravity CLI or pi installed there.
- **Stays in one conversation.** The web, your phone, Telegram, WeChat and Feishu share the same chat, and `hob acp` brings it into your editor.
- **Follows your rules.** You decide what goes ahead and what has to wait for your approval.

## Try it

```bash
HOB_PASSWORD='choose-a-password' npx hob-bot
```

Then open <http://127.0.0.1:30148>. You need Node.js 22.13 or later and a model API key. For Docker, a NAS or a server for several people, see [Self-hosting](https://hob-bot.com/en/self-host/).

## Repositories

| | |
|---|---|
| [**hob-bot**](https://github.com/hob-bot/hob-bot) | Hob itself: server, web interface, cloud desktop and command line |
| [**hob-plugins**](https://github.com/hob-bot/hob-plugins) | The official plugins and apps, and how to write your own |

The source is public under the [Hob Community License](https://github.com/hob-bot/hob-bot/blob/main/LICENSE): free for yourself, your household and your own organization. Questions and ideas are welcome in [Issues](https://github.com/hob-bot/hob-bot/issues).

---

## 中文

**Hob Bot 是一支替你办事的 AI 助手团队。** 交代一句话，它会把费时的工作放到后台去做，能使用真正的浏览器和你自己的电脑，需要你决定的事先来问你。

[官网](https://hob-bot.com) · [官方云服务](https://app.hob-bot.com) · [自行部署](https://hob-bot.com/self-host/) · [更新日志](https://hob-bot.com/changelog/) · [微信交流群](https://github.com/hob-bot/hob-bot/issues/69) · [中文说明](https://github.com/hob-bot/hob-bot/blob/main/README.zh-CN.md)

- **后台完成工作**：小事当场处理，费时的工作交给后台任务。过程可以逐步查看，随时停止或补充要求，做完后结果回到对话里。
- **看得见的浏览器**：助手有自己的云桌面，里面是真正的浏览器。操作画面实时可见，随时可以接手。
- **使用你自己的电脑**：一条命令接入 Mac、Windows 或 Linux。在 macOS 和 Linux 上，还可以把编程任务交给那台电脑上的 Claude Code、Codex、Antigravity CLI 或 pi。
- **同一份对话**：网页、手机、Telegram、微信和飞书共用同一份对话，`hob acp` 还能把它接入编辑器。
- **按你的规则办事**：哪些事可以直接做，哪些必须先经你批准，由你决定。

源代码公开，采用 [Hob Community License](https://github.com/hob-bot/hob-bot/blob/main/LICENSE)，个人、家庭和单位内部可以免费使用。
