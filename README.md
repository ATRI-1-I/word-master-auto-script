<div align="center">

<h1>词达人全自动脚本</h1>

<p><strong>多账号统一管理 · 多任务并行处理 · Windows 桌面即开即用</strong></p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-red.svg" alt="License: MITNC-1.0"></a>
  <a href="https://github.com/ATRI-1-I/word-master-auto-script/stargazers"><img src="https://img.shields.io/github/stars/ATRI-1-I/word-master-auto-script?style=flat" alt="GitHub stars"></a>
  <a href="https://github.com/ATRI-1-I/word-master-auto-script/forks"><img src="https://img.shields.io/github/forks/ATRI-1-I/word-master-auto-script?style=flat" alt="GitHub forks"></a>
  <a href="https://github.com/ATRI-1-I/word-master-auto-script/issues"><img src="https://img.shields.io/github/issues/ATRI-1-I/word-master-auto-script?style=flat" alt="GitHub issues"></a>
</p>

</div>

## 项目简介

不只是点一下“开始”：账号、任务和运行过程都能在一个桌面窗口里管理。多账号状态一目了然，任务可以按需逐个启动，也可以让多个已登录账号并行处理；答题策略、模型和运行节奏都能自己配置，过程还有记录可回看。适合希望少做重复操作、又想看清每一步运行情况的学习研究场景。

## 功能特点

- **独立桌面窗口**：双击程序即可打开，无需浏览器地址栏。
- **多账号管理**：添加、切换账号，并集中查看各账号状态。
- **多任务并行**：可同时启动多个账号的任务，也能单独运行或停止任务。
- **策略按需调整**：提供稳、均衡、仅题库等答题方式；可设置答题间隔，按任务情况选择。
- **模型配置更灵活**：填写自己的模型接口，支持备用模型，并可在设置中测试模型连通性。
- **运行过程可追踪**：按任务查看运行记录、答题轮次和关键数据，便于了解效果、排查问题。
- **避免无效空跑**：连续运行没有进展时会自动停止，减少长时间无效运行。
- **多种登录方式**：支持微信扫码，或配合电脑端微信获取登录状态。
- **界面可个性化**：支持明暗主题和多种强调色。
- **开箱即用**：Windows 用户可直接运行打包好的程序，无需单独安装内置组件。

## 快速开始

1. [直接下载 Windows 程序](https://raw.githubusercontent.com/ATRI-1-I/word-master-auto-script/main/%E8%AF%8D%E8%BE%BE%E4%BA%BA%E5%85%A8%E8%87%AA%E5%8A%A8%E8%84%9A%E6%9C%AC.exe)，下载后双击运行。
2. 在“账号总览”添加并登录本人账号，可扫码登录，也可选择“从电脑微信取”。
3. 在任务清单查看任务，选择单独运行或启动多个账号的任务。
4. 按需要设置答题策略、答题间隔和自己的模型接口；可先测试模型配置。
5. 在运行记录中回看任务执行情况和关键数据。

> **重要提示：** 单元测试只有一次提交机会，答错会永久计分。开始前请确认任务类型，并按界面建议选择“稳”策略。

## Usage, Privacy & Risk

- Use only accounts you own or are authorized to use, and follow the terms of service of the platform and any applicable laws.
- This tool automates interactions with a third-party service. Such automation may violate that service's rules and could result in rate limits, account restrictions, suspension, or termination. During my testing, I did not encounter significant issues; this is only my experience, not a guarantee. Use at your own risk.
- `settings.ini` is shipped without account credentials. Do not commit cookies, tokens, API keys, browser data, or other personal information.
- This project is for learning and research only. It is not affiliated with or endorsed by the third-party platform, and makes no promises of task acceptance, income, or specific results.

## Third-Party Components

See [`第三方声明.txt`](第三方声明.txt) and the licenses included with components in the `_internal` directory.

## License

This project is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
