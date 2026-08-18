# 「人类最强编导」小红书自媒体方法体系 — Skill Index

> 由 cangjie-skill 蒸馏，共产出 **15 个 Skills**。处理时间：2026-08-17。

## 关于本内容集

- **讲者**：小红书博主「人类最强编导」
- **素材**：18 条视频转写（17 条有可用口播证据）
- **一句话主旨**：把内容当作自身资源、用户需求、平台环境和明确任务共同决定的产品，再用系列、IP、复盘与商业设计形成闭环。
- **精华长文**：[DIGEST.md](./DIGEST.md)
- **术语词典**：[GLOSSARY.md](./GLOSSARY.md)

## Skill 列表

### 一、定位与需求

- [`content-positioning`](../skills/content-positioning/SKILL.md) — 用资源、用户、平台和目标的交集决定账号定位。
- [`audience-demand-diagnosis`](../skills/audience-demand-diagnosis/SKILL.md) — 把人口画像深化成需求、心理回报与进入情境。
- [`content-mission-planner`](../skills/content-mission-planner/SKILL.md) — 为单条作品在数据、涨粉、商业、调性、表达中分配主使命。

### 二、选题与传播

- [`viral-four-gates`](../skills/viral-four-gates/SKILL.md) — 以理解、人群、回报、裂变四道门检查传播资格。
- [`emotional-memory-topic`](../skills/emotional-memory-topic/SKILL.md) — 从共同情感记忆把私人经历转成公共共鸣。
- [`extreme-trend-topic`](../skills/extreme-trend-topic/SKILL.md) — 从极致资产或社会矛盾找题，并用事实/能力闸门判断热点。

### 三、表达与内容形态

- [`low-cost-multimodal-script`](../skills/low-cost-multimodal-script/SKILL.md) — 画面先行、声画互补，构造低理解成本脚本。
- [`four-layer-vlog`](../skills/four-layer-vlog/SKILL.md) — 从用户回报、平台表达、素材策略、IP沉淀设计Vlog。
- [`editorial-training-ai`](../skills/editorial-training-ai/SKILL.md) — 建立品鉴式素材库和明确AI创作边界。

### 四、增长与信任

- [`follower-series`](../skills/follower-series/SKILL.md) — 把孤立爆款变成提供持续价值的涨粉系列。
- [`authentic-ip-design`](../skills/authentic-ip-design/SKILL.md) — 在真实底座上放大记忆点，不让设计颠覆信任。
- [`founder-ip-story`](../skills/founder-ip-story/SKILL.md) — 以企业阶段确定IP任务，用证据化故事建立信任。
- [`data-comment-iteration`](../skills/data-comment-iteration/SKILL.md) — 联合漏斗数据与评论语义定位内容故障。

### 五、产品与商业

- [`product-content-fit`](../skills/product-content-fit/SKILL.md) — 从风口周边或兴趣资产发现产品，并反推购买证据内容。
- [`monetization-timing`](../skills/monetization-timing/SKILL.md) — 联合商业空间和增长机会成本决定接广告时机。

## 引用图

```mermaid
graph LR
    P["content-positioning"] ===>|"composes-with"| U["audience-demand"]
    P -->|"precedes"| M["content-mission"]
    U -->|"precedes"| V["viral-four-gates"]
    E["emotional-memory"] ===>|"composes-with"| V
    T["extreme-trend"] ===>|"composes-with"| V
    M -->|"depends-on"| S["multimodal-script"]
    U -->|"depends-on"| G["four-layer-vlog"]
    A["authentic-ip"] ===>|"composes-with"| G
    V -->|"depends-on"| F["follower-series"]
    F ===>|"composes-with"| D["data-comment-iteration"]
    A -->|"depends-on"| C["founder-ip-story"]
    P -->|"depends-on"| R["product-content-fit"]
    R -->|"precedes"| X["monetization-timing"]
    F -->|"precedes"| X
    L["editorial-training-ai"] ===>|"composes-with"| S
```

图例：`-->` 表示依赖/先后，`===>` 表示经常组合使用。关系刻意保持稀疏。

## 推荐学习顺序

1. `content-positioning`：确定账号服务的市场交集。
2. `audience-demand-diagnosis`：把“谁”深化为“为何看”。
3. `content-mission-planner`：给每条作品一个可评价任务。
4. `emotional-memory-topic` / `extreme-trend-topic`：按素材选择选题引擎。
5. `viral-four-gates`：发布前做传播资格检查。
6. `low-cost-multimodal-script` / `four-layer-vlog`：把选题变成表达。
7. `authentic-ip-design` / `follower-series`：沉淀信任与持续关注。
8. `data-comment-iteration`：用真实反馈更新前面各环节。
9. `product-content-fit` / `founder-ip-story` / `monetization-timing`：进入产品和商业闭环。
10. `editorial-training-ai`：作为长期能力训练贯穿全程。

## 典型组合工作流

- **从零起号**：定位 → 需求 → 使命 → 选题 → 四道门 → 脚本/Vlog → 系列 → 复盘。
- **创始人IP**：定位 → 真实IP → 企业阶段与故事 → 产品内容证据 → 复盘。
- **爆款不涨粉**：四道门 → 涨粉系列 → 数据评论迭代 → 变现时机。
- **兴趣变现**：定位 → 产品发现 → 作品使命 → 内容证据 → 商业时机。

## 测试

每个 Skill 都有独立的触发、诱饵和边界测试，集中存放在仓库根目录的 [`tests/`](../tests/) 中。
