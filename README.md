> ⚠️ **已合并到 [Thalamus](https://github.com/sixgodgit/thalamus)** — Hermes 统一模型调度中枢。
> 本仓库不再维护，所有功能已迁移至 Thalamus。

# Expert Delegation Protocol

> 专家委托协议 — Hermes Agent 多模型协作框架

## 定义

Hermes 作为**唯一统一入口**，DeepSeek Chat 固定为**主会话模型**，通过**临时 API 调用**委托其他模型作为专家：

| 专家类型 | 委托模型 | 说明 |
|---------|---------|------|
| **Code** | MiMo 2.5 Pro | 代码、部署、运维、脚本 |
| **Reasoning** | OpenRouter auto | 深度分析、架构设计、跨领域推理 |
| **Vision** | MiMo v2 Omni | 图片分析、视觉理解、OCR |
| **Dangerous** | 多模型验证 | 风险操作先确认再执行 |

## 为什么

- 用户不需要在不同 AI App 之间切换
- 用户不需要手动复制上下文
- 一个入口，所有模型协同
- DeepSeek 保持上下文、理解意图、整合结果
- 硬约束保证稳定性

## 架构

```
User → DeepSeek Chat (主会话)
         ├─ Code    → MiMo 2.5 Pro   (临时委托) → 回主会话
         ├─ Reason  → OpenRouter     (临时委托) → 回主会话
         └─ Vision  → MiMo v2 Omni   (临时委托) → 回主会话
```

## 这不是

- 真模型路由（主模型不切换）
- ai-brain-router（不使用）
- 自动热切换（不碰 config.yaml/.env）

## 文件

- `SKILL.md` — 完整协议定义
- `evolution-lab/` — 进化日志、测试用例、策略文档
- `core_memory.md` — 核心记忆策略
