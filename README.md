# Use AI Skills

> 最后更新时间：2026-12-26 08:04:55 -08:00
> 更新规范：未来每一次更新或修改都必须附上具体的日期和时间。

本公开仓库收录了来源于 `pstack` 的两个独立可用的 MIT 协议 AI Skill 原文，用于优化任务描述与提示词质量。

## 收录技能与推荐工作流

推荐顺序：`/reframe` → `/sharpen`

- **`/reframe`（`reframe/SKILL.md`）**：从你自己的代码、文件和原始描述出发，找出最贴切的领域专业术语（8–12 个，附含义、真实项目/论文链接及可向 Agent 提出的请求），借用 2–3 个解决相似问题的相邻领域概念并说明类比边界，最后用新术语重写你的描述。
- **`/sharpen`（`sharpen/SKILL.md`）**：让任务“更深”而不是“更大”。在重写提示词前先说明该领域顶尖专家会额外做什么、会从什么最原始的材料开始、使用什么具体方法与工具、以及什么外部标准能证明结果正确；随后给出改写后的提示词（要求 Agent 用原型验证可实验决定的选项，并将产品/偏好选择留给人）。
- **`grill-me`（`grill-me/SKILL.md`）**：通过持续追问把模糊想法或方案压力测试清楚，直到达成共识。上游来源：https://github.com/RobMitt/grill-me-skill

## 文件目录

```text
Use-AI-Skills/
├── LICENSE
├── README.md
├── grill-me/
│   └── SKILL.md
├── reframe/
│   └── SKILL.md
└── sharpen/
    └── SKILL.md
```

## 来源与开源协议

- 作者：Lauren Tan (`@poteto`)
- 许可协议：MIT License (`Copyright (c) 2026 Lauren Tan`)，详见仓库根目录 `LICENSE`。
- 上游来源：https://github.com/cursor/plugins/tree/main/pstack
- 镜像仓库：https://github.com/backnotprop/pstack

## 更新记录

- `2026-12-24 21:11:22 -08:00`：初始化公开仓库并收录 pstack 的 reframe 与 sharpen 两个 skill 原文。
- `2026-12-26 08:04:55 -08:00`：新增 RobMitt/grill-me-skill（grill-me/SKILL.md）并补上上游来源链接。
