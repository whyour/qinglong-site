---
pageType: home
description: "青龙文档：部署定时任务管理面板，管理脚本与订阅，使用远程 CLI、OpenAPI 和内置 QLAPI。"

hero:
  name: 青龙
  text: |
    定时任务管理平台
  tagline: 管理 Python、JavaScript、Shell 和 TypeScript 脚本，安排定时执行，在面板或终端查看运行结果。
  actions:
    - theme: brand
      text: 快速开始
      link: /guide/getting-started/first-task
    - theme: alt
      text: CLI 使用指南
      link: /guide/user-guide/cli
    - theme: alt
      text: 3.0 迁移指南
      link: /guide/migration-v3
    - theme: alt
      text: 在线演示
      link: http://demo.qinglong.online:4433/
  image:
    src: https://qn.whyour.cn/logo.png
    alt: Qinglong Logo
features:
  - title: "部署与初始化"
    details: "使用 Docker、Compose、Podman 或 Linux 本机部署，完成初始化并运行第一个任务。<a class=\"ql-feature-link\" href=\"/guide/getting-started/installation-guide\">选择安装方式<span aria-hidden=\"true\"> →</span></a>"
    icon: "📦"
  - title: "定时任务"
    details: "设置秒级定时规则，手动运行或停止任务，查看运行实例与执行日志。<a class=\"ql-feature-link\" href=\"/api/crontab\">了解任务管理<span aria-hidden=\"true\"> →</span></a>"
    icon: "⏱️"
  - title: "脚本与订阅"
    details: "从仓库或单文件地址同步脚本，配置分支、筛选规则和自动添加任务。<a class=\"ql-feature-link\" href=\"/api/subscription\">了解订阅管理<span aria-hidden=\"true\"> →</span></a>"
    icon: "🔄"
  - title: "日志与运行统计"
    details: "查看任务日志、运行中实例和排队状态，通过仪表盘了解执行次数与耗时。<a class=\"ql-feature-link\" href=\"/api/dashboard\">查看仪表盘说明<span aria-hidden=\"true\"> →</span></a>"
    icon: "📊"
  - title: "远程 CLI"
    details: "在终端查询和运行任务、管理订阅，使用 JSON 输出接入自动化流程与 Agent。<a class=\"ql-feature-link\" href=\"/guide/user-guide/cli\">开始使用 CLI<span aria-hidden=\"true\"> →</span></a>"
    icon: "⌘"
  - title: "API 与脚本集成"
    details: "通过 OpenAPI 管理环境变量、配置和依赖，或在脚本中使用内置 QLAPI。<a class=\"ql-feature-link\" href=\"/api/\">查看 API 文档<span aria-hidden=\"true\"> →</span></a>"
    icon: "🔌"
---
