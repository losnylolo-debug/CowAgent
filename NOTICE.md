# 定制版说明（CowAgent 2.4.0 · 内置 Inferway）

本仓库是 [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) 的定制发行版，遵循上游 MIT License（见 `LICENSE`，版权归原作者所有）。我们在其基础上做了以下改动，仅用于中文用户的推广版本：

## 开箱即用的 Inferway 配置
- 默认模型服务商：**Inferway**（`https://api.inferway.ai/v1`，OpenAI 兼容）
- 默认文本模型：`deepseek/deepseek-v4.1-flash-1214`
- 默认界面语言：中文
- 首次启动无需配置 API Key（已内置体验 Key）
- Inferway 注册/充值入口：https://inferway.ai/r/C8EJGF7G （支持支付宝）

## 预置 Agent（按模型应用分类）
| Agent | 用途 | 模型 / 引擎 |
| --- | --- | --- |
| 文本模型（默认） | 日常问答、写作、资料整理、电脑操作 | `deepseek/deepseek-v4.1-flash-1214` |
| 无审查模型 | 无内容审查的开放对话 | `qwen/qwen4-35b-a3b-uncensored` |
| 视频处理模型 | 文生视频 / 图生视频（聚合 `video-generation` 技能） | `deepseek/deepseek-v4.1-flash-1214` + Inferway 视频模型 |
| OpenCode 编程 | 外部编程智能体（ACP） | OpenCode CLI |

## 内置 CLI
- `opencode.exe`（OpenCode CLI v2.6.7，ACP 模式），位于安装目录 `resources/bin/`
- `node.exe`（Node.js 24，供视频生成等脚本技能使用）
- `rg.exe`（ripgrep 15.2.0）

## 更新服务
- 自动更新源：本仓库的 GitHub Releases
  `https://github.com/losnylolo-debug/CowAgent/releases/latest/download/`

## 快捷入口
- 应用左下角 `…` 菜单 → 「Inferway 充值 / 获取额度」
- 对 Agent 提到充值 / 额度 / 余额时，它也会给出推广注册充值链接

## 说明
- 本版本未做代码签名，Windows 首次运行时 SmartScreen 可能提示，选择「仍要运行」即可。
- 视频生成按秒计费，技能内置「先报价、用户确认后再下单」的规则。
