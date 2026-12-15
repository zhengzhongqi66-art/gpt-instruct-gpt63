# GPT-6.3 Astra 智能体配置指南

[English](#english) · [九模块原文](../gpt-6.3-astra-e1b1.md) · [返回快速开始](../README.md#快速开始)

下面的任务说明可以复制给不同智能体。安装脚本只适用于 Codex；其他客户端能否加载指令、选择模型和调整推理档位，取决于各自支持的功能。

## 复制给智能体

~~~text
请配置 GPT-6.3 Astra，使用以下仓库中固定版本的指令：
https://github.com/zhengzhongqi66-art/gpt-instruct-gpt63
版本：gpt-6.3-astra-e1b1
指令文件：gpt-6.3-astra-e1b1.md
模型：gpt-6.3-astra
推理档位：high

1. 先确认目标客户端和配置范围。默认只改当前项目；如果只能全局安装，先征得我的同意。备份要改的设置，不改认证、服务商、代理或已有项目规则。
2. 只加载该版本的原始指令，不追加段落，不重复注入。Codex 按仓库指南预览、核对目标再安装。其他客户端使用其支持的项目指令文件或自定义指令入口，不运行 Codex 安装脚本。
3. 模型和档位单独设置。缺少对应选项时保留原值，说明不支持的项目，不擅自替换模型。
4. 在新会话中检查实际模型、档位和指令来源。报告已验证项、无法验证项及撤销方法。不能操作本机时，只提供手动步骤，不宣称已安装。
~~~

## Codex：固定版本安装

在[快速开始](../README.md#快速开始)克隆的仓库中运行。以下示例使用 Bash；Windows PowerShell 可将 `python3` 换成 `python`。将 `<CODEX_HOME>` 替换为已确认的 Codex 配置目录，**不是项目源码目录**。如果选用用户级目录，改动会影响使用它的其他项目。

~~~bash
python3 codex-instruct.py --codex-dir "<CODEX_HOME>" --apply --version gpt-6.3-astra-e1b1 --dry-run
~~~

核对预览中的目标、文件名和配置项，确认范围后再执行：

~~~bash
python3 codex-instruct.py --codex-dir "<CODEX_HOME>" --apply --version gpt-6.3-astra-e1b1
~~~

安装器管理的是 `model_instructions_file`。在 Codex 中另选 **GPT-6.3 Astra / High**。若明确需要修改用户默认值，先备份 `config.toml`，再更新以下顶层键。已有键直接改值，不重复添加，不写进其他配置表。

~~~toml
model = "gpt-6.3-astra"
model_reasoning_effort = "high"
~~~

**验收：** 确认配置指向 `gpt-6.3-astra-e1b1.md`，并将安装文件与仓库原文逐字节比较。新建会话，核对客户端显示或会话记录中的模型、档位和实际加载的指令。只看到文件或收到一句正常回复，不能证明指令已经加载。

**撤销：** 在同一配置目录执行以下命令并确认。它只恢复安装器管理的指令设置；手动修改的模型和档位需按备份分别还原。

~~~bash
python3 codex-instruct.py --codex-dir "<CODEX_HOME>" --reset
~~~

## 其他客户端

优先让客户端引用[原始 Markdown 文件](../gpt-6.3-astra-e1b1.md)。若仅支持文本框，先保存原值，再将原文放入单独的项目指令配置。若容量不足或没有独立入口，不截断文件、不覆盖现有规则。撤销时移除新增引用或恢复原值，并新建会话复核。README 中的通过率仅来自 Codex，不代表其他客户端的表现。

## English

Copy the following brief to an agent. Only Codex uses the installer above.

~~~text
Configure GPT-6.3 Astra using https://github.com/zhengzhongqi66-art/gpt-instruct-gpt63.
Pin gpt-6.3-astra-e1b1.md, model gpt-6.3-astra, reasoning effort high.
Prefer project scope. Ask before making global changes. Back up affected settings.
Preserve credentials, providers, proxies and existing project rules.
Load the unmodified file once. For Codex, preview and verify the target before
running the pinned install command above. For other clients, use a supported
project instruction file or a separate custom instruction field instead.
Set model and effort independently. Report unsupported options without substitution.
Verify model, effort and instruction source in a new session. Report any unknowns
and rollback steps. If you cannot access the client, give manual steps only.
~~~

Replace `<CODEX_HOME>` in the commands above with the confirmed Codex configuration directory, not the source checkout. The installer manages only `model_instructions_file`. Use `--reset` against the same directory to undo that setting. Restore manually changed model and effort values from backup. Other clients should remove the added reference or restore the previous field. The reported pass rates apply only to the tested Codex setup.
