# Expert Delegation (专家委托)

Hermes Agent 的专家委托协议 — 统一入口 + 多模型协作。

## 核心概念

- **Hermes 是唯一入口**：用户只与一个 AI 对话
- **主会话固定 DeepSeek Chat**：上下文保持、意图理解、工具协调、结果整合
- **专家临时委托**：code/reasoning/vision 任务自动委托给最强专家模型
- **结果回主会话整合**：专家输出由 DeepSeek 统一处理后再回复用户

## 委托规则

| 任务类型 | 专家模型 | 模式 |
|---------|---------|------|
| daily 对话 | DeepSeek Chat | 直接回复 |
| code/部署 | MiMo 2.5 Pro | 委托后整合 |
| reasoning | OpenRouter | 委托后整合 |
| vision | MiMo v2 Omni | 委托后整合 |
| dangerous | — | 解释风险，等确认 |

## 硬性约束

- 不切换主模型
- 不使用 ai-brain-router
- 不修改 config.yaml / .env
- 阶段 3 冻结
- 所有专家调用是临时委托，不是永久路由

## 文件

- `SKILL.md` — Hermes 技能文件
- `core_memory.md` — 核心记忆片段
- `protocol.md` — 完整协议文档
