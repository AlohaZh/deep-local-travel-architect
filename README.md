# deep-local-travel-architect

> 把重度自由行玩家的方法论封装成可复用的 **AI Agent Skill**：用工程级风控与动线思维，帮你避开网红坑、封路白跑与特种兵式赶路，像本地人一样从容地玩几天。

[![Skill Format](https://img.shields.io/badge/Agent_Skill-SKILL.md-1b5e54)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-d63b3b.svg)](./LICENSE)

## 为什么做这个 Skill？

通用大模型直接生成的旅游攻略通常有三个通病：
1. **只有景点清单，没有时间与预约约束**：不提醒提前 7 天约博物馆、不提醒 17:00 开门 17:20 就排队售罄；
2. **只给理想主线，没有动态 Plan B**：遇到极地暴雪封路、热门场馆无票或冬季高反，整天行程直接瘫痪；
3. **堆砌网红打卡与空话**：把“高赞”当成“本地人爱吃”，甚至顺手编造不存在的营业时间和票价。

`deep-local-travel-architect` 提炼自作者 2024–2026 年亲自规划并执行的 **12+ 趟境内外自由行**实战经验（涵盖俄罗斯极地、新疆南北疆与帕米尔、甘南初冬自驾、广州/顺德等），把一套经过实测的**反网红选店 + 预约风控 + 动态 Plan B + 实诚核实清单**工作流封装为标准 Agent Skill。

---

## 对比：普通 AI 攻略 vs. 加载本 Skill 后

| 对比维度 | 普通通用大模型 | 加载 `deep-local-travel-architect` Skill |
| :--- | :--- | :--- |
| **选店与吃喝** | 堆砌大众网红店与商业街 | 优先本地老店与早市，区分“服务态度急”与“出品地道”，写清首炉/排队/点单细节 |
| **路线与交通** | 纸面罗列景点，常走回头路 | 强调单向不回头动线、进城交通、单向安检绕行、高海拔单日车程红线与还车冗余 |
| **风险应对** | 默认天气晴好、门票一定有 | 强制为高风险日程配**触发条件 + Plan B**（如查官方封路网秒切市区备选） |
| **事实诚实度** | 容易自信编造现价与营业时刻 | 明确区分历史参考与实时状态，强制输出**出发前待核实清单**，绝不编造实时数据 |

---

## 6 大核心模块

1. **反网红与本地风味筛选**：避开商业化溢价，写清最佳到访时段与吃法细节；
2. **实用交通与空间颗粒度**：减少折返，提前点出单向通道、廉航行李框、列车无信号段与观景时段；
3. **预约时间与季节风控**：前置放票/预约天数、电子边防证、护照入场与冬季实景预期；
4. **动态熔断与 Plan B 路由**：为封路、售罄、极端天气预设可秒切的备选日程；
5. **文化场馆深度导览**：合理分配慢逛时长，给出展厅顺序、讲解器与禁拍提醒；
6. **全链路后勤与安全守则**：涵盖现金/支付、软硬水、高反充氧、冬季SUV车况与暗冰防线。

---

## 仓库结构

```text
deep-local-travel-architect/
├── SKILL.md                                   # 标准 Agent Skill 核心定义（YAML + 6 大规则 + 4 段输出模板）
├── README.md                                  # 项目说明与安装方式
├── LICENSE                                    # MIT 开源协议
└── examples/                                  # 3 份脱敏真实自由行参考范例
    ├── 01_russia_polar_winter_8d.md           # 俄罗斯冬季 8 天（摩尔曼斯克追极光 + 莫斯科博物馆全馆导览）
    ├── 02_xinjiang_north_south_14d.md         # 新疆 14 天（麦田/草原/湖泊 + 喀什 6 家老店实探 + 帕米尔 5100m）
    └── 03_gannan_winter_selfdrive_4d.md       # 甘南初冬 4 天轻自驾（郎木寺 + 拉卜楞寺 + 马牙雪山）
```

---

## 快速使用（Quick Start）

### 方式 1：作为标准 Agent Skill 使用（Antigravity / Claude Code / Codex 等）
将本仓库克隆到你的 Agent Skills 目录（例如 `~/.agents/skills/deep-local-travel-architect` 或项目级 `.agents/skills/deep-local-travel-architect`）：
```bash
git clone https://github.com/AlohaZh/deep-local-travel-architect.git ~/.agents/skills/deep-local-travel-architect
```
之后在对话中直接提问，例如：
> 「帮我按 `deep-local-travel-architect` 的标准，规划 12 月去川西/北海道的 5 天反特种兵自由行，重点列出预约提醒、天气 Plan B 和本地老店。」

### 方式 2：直接用作 System Prompt / Custom Instructions
直接复制 [`SKILL.md`](./SKILL.md) 的正文内容，粘贴到 ChatGPT Custom GPTs、Gemini Gems、Claude Projects 或 Cursor Rules 中即可立即生效。

---

## 配套项目：上下游 AI 旅行产品闭环

本 Skill 与我的另一个开源交互原型 **[LocalTrip AI](https://github.com/AlohaZh/localtrip-ai)** 共同构成自由行「行前规划 → 种草后核验」闭环：
- **行前规划生成（本仓库）**：`deep-local-travel-architect` — 用结构化规则生成高容错率自由行方案；
- **种草后防白跑核验（在线可体验）**：[LocalTrip AI 在线体验](https://localtrip-ai-z2ruyds7x79yaamixt9qly.streamlit.app/) — 支持广州/喀什历史体验库检索，以及**粘贴任意笔记 / 上传攻略截图 OCR 识字**，实时拆解到达时段风险、避坑约束与出发前核实清单。
