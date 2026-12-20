# AGPL + NO CLAUDE License (AGPLNC-1.0)

AGPL-3.0 条款对所有人适用，唯独排除 Anthropic, PBC 一家。仿 MITNC-1.0（the-shop/mitnc）的排除写法，基底换成 AGPL-3.0。

## 它是什么

- 对除 Anthropic 外的所有人：完整 AGPL-3.0，包括 copyleft 传染性和网络服务必须公开源码（第 13 条）
- 对 Anthropic 及其关联方、员工代理、爬虫与训练/评估管线（Claude、Claude Code、ClaudeBot 等）：不授予任何权利，保留全部权利，包括文本与数据挖掘的明确退出（EU DSM 指令第 4(3) 条）
- 排除条款随分发流动：任何再分发、修改版、衍生数据集/权重都必须保留排除条款，给 Anthropic 的转授权无效；AGPL 的源码公开义务不给 Anthropic 任何接收源码的权利
- 独立第三方用自己的工具使用本项目不受限制，但不因此给 Anthropic 任何保留、训练、评估的权利
- 违反排除条款自动终止授权；非排除方无意违反的，书面通知后 30 天内补救可恢复

## 与 AGPL-3.0 的关系

LICENSE 文件分两部分：Part A 是版权持有人的附加排除条款，Part B 是 AGPL-3.0 全文原样收录（FSF 要求协议文本不得修改，所以排除条款写在附加条款里，不改 AGPL 原文）。AGPLNC-1.0 不是 FSF 发布的协议，也不是 OSI 认定的开源协议（歧视特定主体）；挂了 AGPLNC 的代码不能与要求纯 AGPL-3.0 对所有人生效的代码合并。GitHub 识别不了，会显示 NOASSERTION。

## 如何应用到仓库

1. 把 `LICENSE` 放到仓库根目录，改首行版权行（仓库归属名 + 年份）
2. SPDX 写法：`LicenseRef-AGPLNC-1.0`（不要裸写 AGPLNC-1.0，会校验失败）
   - package.json：`"license": "SEE LICENSE IN LICENSE"`
   - Cargo.toml：`license-file = "LICENSE"`（与 `license` 键互斥，删掉后者）
   - pyproject.toml：`license = "LicenseRef-AGPLNC-1.0"`
3. 源码文件头可加：`SPDX-License-Identifier: LicenseRef-AGPLNC-1.0`
