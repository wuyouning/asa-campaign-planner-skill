# ASA Campaign Planner

Apple Search Ads 四广告系列智能规划工具。

## 快速开始

### 安装 skill

将 `asa-campaign-planner.skill` 文件放入你的 OpenClaw skills 目录：

```bash
cp asa-campaign-planner.skill ~/.openclaw/extensions/your-agent/skills/
```

或使用 clawhub 安装：

```bash
clawhub install asa-campaign-planner
```

### 使用方式

在 OpenClaw 中，对 ASO 专家 agent 说：

```
帮我用 asa-campaign-planner，为[国家]市场生成 ASA 四广告系列方案
```

## 功能说明

本 skill 可以为指定国家生成完整的 Apple Search Ads 规划文档，包含：

1. **策略总结** — 市场目标、旧广告表现、核心风险、整体建议
2. **标准命名** — 四个广告系列及广告组的标准化命名
3. **广告系列设计** — 目的、结构、关键词、否定词、操作注意事项
4. **代码块复制版** — 可直接粘进苹果后台的关键词列表
5. **出价/CPA 指引** — 目标 CPA、默认出价、调价规则、停词阈值
6. **飞书文档生成** — 一键生成在线文档

## 输入要求

- 目标国家
- App 名称 / App ID
- 历史 ASA 广告数据（如有）
- 竞品列表（如有）

如无历史数据，skill 会引导从点点数据获取关键词热度信息。

## 四广告系列结构

| 广告系列 | 目的 | 出价层级 |
|---------|------|---------|
| 最大化 | Search Match + 最大覆盖获词 | 最低 |
| 探索广泛 | 人工 Broad 扩展 | 中等 |
| 精准匹配-竞品 | 竞品意图流量 | 中等 |
| 精准匹配-场景 | 主转化 | 最高 |

## 命名规范

遵循 `ASA工作流` 文档标准：

- 广告系列：`YYMMDD-国家-搜索结果-投放形态`
- 广告组：`关键词组名称-使用语言-素材类型`

例如：
- `260423-印尼-搜索结果-最大化`
- `260423-印尼-搜索结果-探索广泛`
- `260423-印尼-搜索结果-精准匹配-竞品`
- `260423-印尼-搜索结果-精准匹配-场景`

## 适用场景

- 新市场 ASA 冷启动规划
- 现有市场 ASA 结构优化
- 将历史投放数据转化为可复用方案
- 生成可直接复制到苹果后台的关键词包

## 文件说明

```
asa-campaign-planner/
├── SKILL.md              # Skill 源码（供 clawhub 发布）
├── asa-campaign-planner.skill  # 打包后的 skill 文件
├── README.md             # 本文件
└── LICENSE               # MIT License
```
