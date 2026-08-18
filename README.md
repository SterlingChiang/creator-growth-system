# Creator Growth System

一套面向内容创作者的 Codex Skills 合集，覆盖从账号定位、用户需求和内容策划，到系列增长、个人 IP、数据迭代、产品设计与商业变现的完整工作流。

这不是一个笼统的“自媒体助手”，而是 15 个边界清晰、可独立触发的 Skills。Codex 会根据用户当前的问题自动选择对应方法，而不必一次加载整套系统。

## 方法来源

本项目的方法论蒸馏自自媒体教学博主 **「人类最强编导」** 的系列公开视频，首个版本基于 18 条视频内容整理，后续会持续更新。

项目对视频中的框架、原则、案例和失败模式进行了重新组织、交叉验证与可执行化处理，并加入了适用边界、平台时效性提醒和触发测试。它是独立、非官方的学习与实践项目，不代表原博主本人，也未获得其背书。

## 持续更新

本项目会持续更新，主要包括：

- 蒸馏博主后续发布的自媒体教学内容；
- 根据平台规则、内容形态和商业环境变化修订过时判断；
- 根据真实调用结果优化 Skill 的触发条件、执行步骤和边界；
- 增加新的正向、诱饵和边界测试，减少 Skills 之间的误触发；
- 在不破坏原子性的前提下合并重复方法或新增必要能力。

## 包含的 15 个 Skills

| Skill | 解决的问题 |
|---|---|
| [`content-positioning`](./skills/content-positioning/SKILL.md) | 从自身资源、用户、平台和目标的交集确定账号定位 |
| [`audience-demand-diagnosis`](./skills/audience-demand-diagnosis/SKILL.md) | 把人口画像深化成真实需求、心理回报和使用情境 |
| [`content-mission-planner`](./skills/content-mission-planner/SKILL.md) | 在数据、涨粉、商业、调性和表达中确定单条内容的主任务 |
| [`viral-four-gates`](./skills/viral-four-gates/SKILL.md) | 检查内容是否易懂、关联足够人群、提供回报并具有裂变理由 |
| [`emotional-memory-topic`](./skills/emotional-memory-topic/SKILL.md) | 把私人经历连接到具体、可信的共同情感记忆 |
| [`extreme-trend-topic`](./skills/extreme-trend-topic/SKILL.md) | 从极致资产或社会矛盾找选题，并判断热点是否值得追 |
| [`low-cost-multimodal-script`](./skills/low-cost-multimodal-script/SKILL.md) | 用画面先行和声画互补构造低理解成本短视频脚本 |
| [`four-layer-vlog`](./skills/four-layer-vlog/SKILL.md) | 从用户回报、表达、素材和 IP 四层设计 Vlog |
| [`follower-series`](./skills/follower-series/SKILL.md) | 把一次性爆款改造成能够持续涨粉的内容系列 |
| [`authentic-ip-design`](./skills/authentic-ip-design/SKILL.md) | 在真实底座上设计有记忆点且不破坏信任的个人 IP |
| [`founder-ip-story`](./skills/founder-ip-story/SKILL.md) | 根据企业阶段设计创始人 IP 目标与证据化品牌故事 |
| [`data-comment-iteration`](./skills/data-comment-iteration/SKILL.md) | 联合漏斗数据和评论语义定位内容故障并设计下一轮实验 |
| [`editorial-training-ai`](./skills/editorial-training-ai/SKILL.md) | 建立可检索素材库，并划分人类判断与 AI 辅助的边界 |
| [`product-content-fit`](./skills/product-content-fit/SKILL.md) | 从风口或兴趣发现产品，再由购买证据反推内容形式 |
| [`monetization-timing`](./skills/monetization-timing/SKILL.md) | 比较商业空间、报价、增长机会成本和信任，决定变现时机 |

完整关系图、学习顺序和组合工作流见 [`docs/INDEX.md`](./docs/INDEX.md)。浓缩方法长文见 [`docs/DIGEST.md`](./docs/DIGEST.md)。

## 安装到 Codex

### 安装全部 Skills

```bash
git clone https://github.com/SterlingChiang/creator-growth-system.git
cd creator-growth-system
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/* "${CODEX_HOME:-$HOME/.codex}/skills/"
```

### 只安装一个 Skill

```bash
cp -R skills/content-positioning "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后开启一个新的 Codex 任务，使 Skill 列表重新载入。无需记住 Skill 名称，直接描述问题即可，例如：

> 我会摄影、烘焙和数据分析，但不知道自媒体应该选择什么定位。

Codex 应自动调用 `content-positioning`。

## 仓库结构

```text
creator-growth-system/
├── README.md
├── LICENSE
├── skills/                 # 15 个可独立安装的 Codex Skills
│   └── <skill-name>/
│       ├── SKILL.md
│       └── agents/openai.yaml
├── tests/                  # 触发、诱饵和边界测试及结果
└── docs/                   # 方法精华、术语和 Skill 关系索引
```

## 测试

初始版本包含 90 条测试：

- 45 条应触发场景；
- 30 条不应触发的诱饵场景；
- 15 条边界模糊场景。

每个 Skill 的测试集与结果位于 [`tests/`](./tests/) 对应目录。测试用于检查触发精度和相邻 Skill 的分流，不代表平台流量或商业结果保证。

## 使用边界

- 平台规则、分发机制和广告市场会变化，具体数字只应作为待验证假设；
- 所有增长方法都不能替代事实核验、合规、隐私保护和创作者的长期可持续性；
- 本项目不承诺爆款、涨粉数量或商业收入；
- 涉及医疗、法律、金融等高风险内容时，应增加专业审查。

## License

本项目以 [MIT License](./LICENSE) 发布。许可证适用于本仓库原创的 Skill 编排、说明和测试；项目提及的第三方名称、案例及短引文，其相关权利仍归各自权利人所有。
