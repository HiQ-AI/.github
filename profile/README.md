<div align="center">

<img src="https://www.hiq.earth/logo.png" alt="HiQ Logo" width="120" />

# HiQ-AI | 海科数据

**Life Cycle Assessment Data Intelligence Platform**

**全生命周期评价数据智能平台**

[![国内站](https://img.shields.io/badge/国内站-hiqlcd.com-blue)](https://www.hiqlcd.com)
[![Global](https://img.shields.io/badge/Global-hiq.earth-green)](https://hiq.earth)
[![Cortex Desktop](https://img.shields.io/badge/Cortex_Desktop-Download-orange)](https://github.com/HiQ-AI/cortex-desktop/releases)

</div>

---

## About | 关于我们

**English**

Shanghai HiQ Smart Data Co., Ltd. is a Life Cycle Assessment (LCA) data technology company founded by a team of LCA experts and engineers. We address the market gap for rule-compliant, comprehensive, and up-to-date Chinese LCA data that aligns with global sustainability standards. Our platform provides professional LCA data resources, intelligent tools, and data services to support corporate sustainability, government policy, and academic research.

**中文**

上海海科智慧数据科技有限公司是一家专注于生命周期评价（LCA）数据技术的公司，由 LCA 领域专家和工程师团队创立。我们致力于填补国内"合规、完整、及时"的本土 LCA 数据缺口，为企业可持续发展、政府决策和学术研究提供专业的数据资源、智能工具与数据服务。

---

## Products | 核心产品

### HiQLCD — Chinese Life Cycle Inventory Database | 中国生命周期清单数据库

HiQLCD is a high-quality, locally developed LCA database covering 25+ Chinese industry sectors with 15,000+ datasets, including energy, raw materials, processing, transportation, and more. It is designed to support carbon footprint accounting, environmental impact assessment, EU CBAM compliance, battery passport requirements, and corporate carbon disclosure initiatives.

HiQLCD 是自主研发的高质量本土 LCA 数据库，覆盖 25+ 中国行业领域，提供 15,000+ 数据集，涵盖能源、原材料、加工工艺、运输等核心领域，支持碳足迹核算、环境影响评估、欧盟 CBAM 合规、电池护照及企业碳信息披露等应用场景。

- 📊 15,000+ datasets | 15,000+ 数据集
- 🏭 25+ Chinese industry sectors | 覆盖 25+ 中国行业
- 📋 ISO 14040/44, ISO 14067 & ILCD compliant | 符合国际标准
- 🔗 Compatible with openLCA, SimaPro & more | 兼容主流 LCA 软件
- 🔄 Regular version updates | 定期版本更新

### Integrated Data Resources | 集成数据资源

In addition to HiQLCD, our platform provides access to a curated collection of global LCA databases:

除 HiQLCD 外，平台还集成了多个国际知名 LCA 数据库：

- **ecoinvent** — Global LCA database covering 100+ countries | 全球 LCA 数据库，覆盖 100+ 国家
- **HiQLCD-AL** — Aluminum industry specialized database | 铝行业专业数据库
- **Lithium Battery Carbon Footprint Database** | 锂电池碳足迹背景数据库
- **Carbonminds** — Chemical industry LCA data | 化工行业 LCA 数据
- And more | 持续扩展中

### HiQ Cortex — AI-Powered LCA Data Workbench | AI 驱动的 LCA 数据工作台

HiQ Cortex is our AI-native data intelligence platform built on a multi-agent architecture. It brings intelligent search, dataset matching, knowledge management, and automated workflows to the LCA data ecosystem.

HiQ Cortex 是基于多智能体架构的 AI 原生数据智能平台，为 LCA 数据生态提供智能搜索、数据集匹配、知识管理和自动化工作流等能力。

- 🤖 Multi-Agent collaboration (Agent Teams) | 多智能体协作
- 🔍 Intelligent dataset search & matching | 智能数据集搜索与匹配
- 🧠 Shared knowledge base with auto-curation | 共享知识库与自动审核
- ⚡ Extensible Skills system | 可扩展的技能体系
- 📡 OpenSearch-powered retrieval | 基于 OpenSearch 的检索引擎

---

## Open-Source Agent Tools | 开源工具矩阵

| Layer / 层级 | Tool / 工具 | Use it to / 用途 |
| --- | --- | --- |
| Agent operations / 通用 Agent 运维 | [Fixer](https://github.com/HiQ-AI/fixer) | Claim tasks and hand off results / 认领任务、交接成果 |
| | [Merc](https://github.com/HiQ-AI/merc) | Manage local CLI sessions and a shared message board / 调度本地终端会话、共享消息 |
| | [Comms](https://github.com/HiQ-AI/comms) | Wake agents on matching IM events / 收到指定即时消息时唤醒 Agent |
| | [Handler](https://github.com/HiQ-AI/handler) | Query databases and request temporary access or change approval / 查询数据库、申请临时权限或变更审批 |
| | [Cortex CLI](https://github.com/HiQ-AI/cortex-cli) | Install and upgrade tools, check identities / 安装升级工具、检查身份配置 |
| Domain data / 领域数据 | [Tinker](https://github.com/HiQ-AI/tinker) | Edit and validate LCA datasets in HiQ Editor / 编辑、校验 LCA 数据集 |
| | [Environmental Data](https://github.com/HiQ-AI/environmental-data) | Search background datasets and published EPDs / 检索背景数据集与已发布的环境产品声明 |
| | [Agent Skills](https://github.com/HiQ-AI/agent-skills) | Give agents reusable workflows / 为 Agent 提供可复用的工作流程 |
| | [Plugins](https://github.com/HiQ-AI/plugins) | Install packaged agent capabilities / 安装打包好的 Agent 扩展 |

### Example workflow | 协作示例

```mermaid
flowchart LR
    A["Controller / 主控"] --> B["Cortex CLI: install and check tools"]
    B --> C["Controller ready / 主控就绪"]
    C --> M["Merc: local workers and message board"]
    D["Comms: watch IM"] -->|wake| C
    C --> F["Fixer: claim and hand off tasks"]
    C --> H["Handler: request database access"]
    C --> E["Environmental Data: find datasets"]
    C --> T["Tinker: edit drafts"]
```

---

## Downloads | 下载

### Cortex Desktop

> HiQ Cortex — AI-Powered LCA Data Workbench
>
> Available for macOS, Windows, and Linux.

👉 **[Download Latest Release](https://github.com/HiQ-AI/cortex-desktop/releases)**

See [cortex-desktop](https://github.com/HiQ-AI/cortex-desktop) for release notes and installation instructions.

---

## Ecosystem & Standards | 生态与标准

We are proud to be part of the global LCA ecosystem:

我们积极参与全球 LCA 生态建设：

- 🤝 [ecoinvent](https://ecoinvent.org) — Data partnership | 数据合作伙伴
- 🌐 [openLCA](https://www.openlca.org) — Software ecosystem collaboration | 软件生态协同
- 📚 LCDN — Contributing to global LCA data network | 参与全球 LCA 数据网络建设
- 📋 ISO 14040/44 · ISO 14067 · ILCD · EU CBAM

---

## Get in Touch | 联系我们

- 🌐 China: [www.hiqlcd.com](https://www.hiqlcd.com)
- 🌍 Global: [hiq.earth](https://hiq.earth)
- 📧 Email: info@hiqlcd.com
- 📞 Phone: +86-21-61810170
- 📍 Shanghai, China

---

<div align="center">

*Specializing in LCA data resources, professional tools, and intelligent data services.*

*专注于全生命周期数据资源、专业工具与智能数据服务。*

</div>
