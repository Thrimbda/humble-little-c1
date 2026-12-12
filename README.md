# humble-little-c1

我的个人 agent skills 仓库。

```text
skills/
  frontend/
    SKILL.md                 # 前端工程默认值与产品气质
    references/              # 架构、视觉基础与组件规范
    assets/                  # 配色情绪板
  environments/
    SKILL.md                 # 个人机器与云服务环境指南
    references/              # 机器资料、AWS/阿里云用法与 SOPS 加密凭据
    scripts/                 # 通过加密凭据调用 AWS / 阿里云 CLI
  domains/
    SKILL.md                 # 域名分工与 Cloudflare DNS 配置
    references/              # 域名资料、操作说明与 SOPS 加密 token
    scripts/                 # 通过加密凭据调用 Cloudflare API
  codex-usage/
    SKILL.md                 # Codex app-server socket、schema 与会话操作
    references/              # RPC 消息与 Unix WebSocket 直连示例
  pi-supervision/
    SKILL.md                 # 本机 pi 的逐轮调度、回传、纠偏与独立验收
    references/              # 环境选择、事件协议和轮次记录
    scripts/                 # 保留记录的 runner 与协议/中断测试
  strategy-evaluation/
    SKILL.md                 # Maker、Taker 与共享资金组合的策略评价
    references/              # 成交、盘口、复利与抽样口径
    agents/                  # Codex 展示与调用提示
  interactive-explainer/
    SKILL.md                 # 交互式 HTML 讲解，可选配音与视频导出
    references/              # HTML 运行、TTS 选择、视频导出与验证
scripts/
  install-skills.sh           # 安装本仓库的全部 skills
```

## 编写 skill

现有的 [environments skill](skills/environments/SKILL.md) 提供个人机器的定位、配置和连接方式，以及 AWS、阿里云账号的访问入口。机器资料、云服务与加密凭据的用法放在对应的 `references/` 中。

新增 skill 时，在 `skills/<skill-name>/SKILL.md` 中填写 frontmatter 的 `name`、`description` 和正文；安装脚本会自动发现全部 skills。

[前端设计与实现 skill](skills/frontend/SKILL.md) 包含任务组织、视觉基础、组件与数据表达规范；主文件和参考文档均随 skill 目录安装。

[Codex Usage skill](skills/codex-usage/SKILL.md) 说明如何核对 app-server 协议，通过 socket 创建或继续会话、选择模型与思考强度，并接收及读回输出。

[Pi Supervision skill](skills/pi-supervision/SKILL.md) 通过持久 RPC stdio 调度本机 pi-coding-agent，支持多轮派工、运行中纠偏与取消，逐轮保留输入、流式事件、文字结果和审查证据。按实际宿主选择工具链，附带 POSIX runner；模型、路径和资源预算按任务指定。

[交易策略评价 skill](skills/strategy-evaluation/SKILL.md) 用于复盘成交、比较策略与审查样本外证据。按项目约束评估真实执行、净盈利速度和复利增长，保留 `$strategy-evaluation` 调用名。

[交互式讲解与视频 skill](skills/interactive-explainer/SKILL.md) 将交互式 HTML 作为独立交付物，按需要选择 Edge TTS、CosyVoice3 或已有录音，并从同一场景导出讲解视频。

## 安装

需要 Node.js **22.20.0 或更新版本**及 npm 提供的 `npx`。首次运行需要联网下载官方 [skills.sh CLI](https://github.com/vercel-labs/skills)。

```bash
# 交互安装：选择软链接或复制方式，确认后安装到全部目标 agents
./scripts/install-skills.sh

# 静默安装：自动确认，成功时没有输出；失败时输出错误并返回非零状态
./scripts/install-skills.sh --quiet

# --yes / -y / --silent / -q 都是静默模式的别名
./scripts/install-skills.sh --yes
```

从其他工作目录调用脚本也可以；安装源始终是脚本所在的仓库。

两种模式都安装到官方 CLI 支持全局安装的全部 **75 个 agent** 的用户级目录，包括未安装的 agent。交互模式选择安装方式并确认，静默模式自动使用默认软链接方式。

软链接模式会把 skill 复制到 `~/.agents/skills/`，供 Codex、Cursor 等使用共享目录的 agent 读取，再为需要独立目录的 agent 建立软链接，例如 Claude Code 的 `~/.claude/skills/`、Pi 的 `~/.pi/agent/skills/` 和 Windsurf 的 `~/.codeium/windsurf/skills/`。具体路径由官方 CLI 处理；软链接不可用时按其规则回退为复制。

脚本固定使用 `skills@1.5.23`。该版本的 `--all --global` 或自动检测会包含不支持全局安装的 agent，因此两种模式都显式传入支持全局安装的全部 agent 标识，排除仅支持项目安装的 Eve 和 PromptScript；升级 CLI 时应同步核对脚本中的名单。

修改仓库中的 skill 后，重新运行安装命令即可更新安装副本；同名的已安装 skill 会被覆盖。仓库文件与安装副本之间不会自动同步。
