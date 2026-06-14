# Expert Delegation 协议 v2.0

## 1. 协议定义

Expert Delegation（专家委托）是 Hermes Agent 的多模型协作机制。
这不是模型路由（model routing），主模型永不切换。

## 2. 角色分工

### Hermes（协调器）
- 统一入口，用户只与 Hermes 对话
- 管理上下文和会话
- 判断任务类型并决定委托目标
- 整合专家结果
- 执行最终回复

### DeepSeek Chat（主会话）
- 上下文保持
- 用户意图理解
- 工具协调
- 专家结果整合
- 所有 daily 任务直接处理

### MiMo 2.5 Pro（code 专家）
- 代码生成、调试、优化
- 系统运维、部署方案
- Docker/Nginx/systemd 管理

### OpenRouter（reasoning 专家）
- 深度分析、架构设计
- 复杂规划、跨领域推理
- 长期策略制定

### MiMo v2 Omni（vision 专家）
- 图片识别、OCR
- 视觉分析、截图解读

## 3. 委托流程

```
用户输入 → DeepSeek 判断任务类型
  ├── daily → DeepSeek 直接回复
  ├── code → 委托 MiMo 2.5 Pro → 结果回 DeepSeek
  ├── reasoning → 委托 OpenRouter → 结果回 DeepSeek
  ├── vision → 委托 MiMo v2 Omni → 结果回 DeepSeek
  └── dangerous → 解释风险 → 等确认 → 执行/取消
```

## 4. 安全约束

- Code/Reasoning/Vision 专家结果须经 DeepSeek 审核后再回复用户
- Dangerous 操作必须先解释风险并等待用户确认
- 禁止隐式危险操作（如 code 专家直接执行系统命令）
- 所有委托都有超时机制
- 不修改 config.yaml / .env
- 不使用 ai-brain-router / custom endpoint / 127.0.0.1:9880

## 5. Qwen 审计结果

2026-06-14 经 Qwen (qwen/qwen3.7-plus) 审计：**有条件通过**

强制整改项（已纳入协议）：
1. 专家结果沙箱过滤后进主会话
2. Code/Reasoning/Vision 禁止执行系统修改/网络请求/敏感访问
3. 委托最大深度限制 + 确认等待超时

## 6. 版本历史

- v2.0 (2026-06-14): 从 model-routing 重构为 expert-delegation
- v1.0 (2026-06-13): 初始 phase 2 协议
