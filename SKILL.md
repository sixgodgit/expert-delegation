---
name: expert-delegation
category: core
description: >-
  专家委托协议。Hermes 是统一入口，DeepSeek 主会话保持上下文，
  code/reasoning/vision 委托给对应专家模型，结果回 DeepSeek 整合。
  这不是模型路由。这是统一入口 + 专家委托。
tags: [expert-delegation, routing, model, multi-model]
triggers:
  - 每次用户提问后，先判断任务类型
  - daily → DeepSeek 直接回复
  - code → 委托 MiMo 2.5 Pro 专家，结果回 DeepSeek 整合
  - reasoning → 委托 OpenRouter 强模型专家，结果回 DeepSeek 整合
  - vision → 委托 MiMo v2 Omni 专家，结果回 DeepSeek 整合
  - dangerous → 先解释风险，等确认
---

# 专家委托协议 Expert-Delegation Protocol

## 核心理念

```
这不是模型路由。
这是“统一入口 + 专家委托”。
```

Hermes 的价值不是多模型切换，而是：
- **统一入口** — 用户只需要和 Hermes 对话
- **统一记忆** — 所有上下文在 DeepSeek 主会话中保持
- **统一工具链** — 所有工具调用通过主会话调度
- **统一执行** — 专家结果回到主会话整合输出

## 协议摘要

1. **Hermes 是唯一统一入口。**
2. **用户只需要和 DeepSeek 主会话对话。**
3. **DeepSeek 负责：**
   - 上下文保持
   - 用户意图理解
   - 工具协调
   - 专家结果整合
   - 最终回复
4. **code 任务：** 委托 MiMo 2.5 Pro 专家 → 结果回 DeepSeek 整合
5. **reasoning 任务：** 委托 OpenRouter 当前可用强模型专家 → 结果回 DeepSeek 整合
6. **vision 任务：** 委托 MiMo v2 Omni 专家 → 结果回 DeepSeek 整合
7. **用户不需要打开不同 AI App。**
8. **用户不需要手动复制上下文。**
9. **不再声称这是“真模型路由”。**
10. **这是“专家委托机制 expert-delegation”。**

## 核心流程

```
用户提问
  |
  +-- dangerous? → 解释风险 → 等确认 → 安全替代方案
  |
  +-- 含图片？ → 委托 MiMo v2 Omni 专家 → DeepSeek 整合
  |
  +-- code/运维/部署？ → 委托 MiMo 2.5 Pro 专家 → DeepSeek 整合
  |
  +-- 深度分析/复杂推理？ → 委托 OpenRouter 专家 → DeepSeek 整合
  |
  +-- 以上都不是 → DeepSeek 直接回复
```

## 专家调用方式

通过 execute_code 临时调用对应模型 API。三个完整模板见 `references/api-call-patterns.md`。

核心步骤：
1. 从 `.env` 读取 API key
2. 临时清空 `HTTPS_PROXY`（urllib 不支持 SOCKS5）
3. 调用目标模型 API
4. 解析返回内容
5. **专家结果回到 DeepSeek 主会话整合后输出**

## 安全约束（Qwen 审计后补充 — 2026-06-14）

独立审计员 Qwen（qwen/qwen3.7-plus via OpenRouter）对协议进行了独立审查。判定"有条件通过"，提出三项强制整改要求，已写入协议：

### A. 专家结果必须经过安全过滤
- 所有专家返回的数据必须经过格式校验（JSON/纯文本）后，方进入 DeepSeek 主会话整合
- 若专家返回的数据包含可执行代码片段、系统命令或非预期格式，必须先人工审查或丢弃
- **禁止** 将专家原始输出直接拼接到主会话回复中不经过过滤

### B. 专家越权防护
- **Code 专家**：只能生成代码文本，不得执行任何涉及系统修改、外部网络、敏感文件的操作
- **Reasoning 专家**：只能提供分析和建议，不得直接推导敏感决策或绕过确认流程
- **Vision 专家**：只能提供图像描述/文字提取，不得独立执行后续操作
- 任何专家操作触及系统修改边界时，必须中断专家流程，移交 Dangerous 专家进行用户确认

### C. 防死锁机制
- 单次任务的专家委托深度 ≤ 2 层（禁止专家再委托专家）
- 若 Dangerous 专家等待用户确认而超时（> 5 分钟），主会话输出"等待用户确认中，继续时请回复"并释放锁
- 用户确认后重新发起委托，不保留之前的挂起状态

## 硬性边界

1. ❌ 不使用 ai-brain-router
2. ❌ 不使用 custom endpoint
3. ❌ 不连接 127.0.0.1:9880
4. ❌ 不修改 ~/.hermes/config.yaml
5. ❌ 不修改 ~/.hermes/.env
6. ❌ 不自动切换主会话模型
7. ❌ 不销毁当前会话
8. ❌ 不进入阶段 3
9. ⚠️ dangerous 任务必须先解释风险并等待确认
10. ✅ 稳定性优先于自动化

## 参考文件

| 文件 | 内容 |
|------|------|
| `references/api-call-patterns.md` | 三个专家模型的 API 调用模板 |
| `references/gateway-crash-diagnosis.md` | Gateway 崩溃循环（SOCKS5 + --replace）诊断 |
| `references/qwen-audit-pattern.md` | Qwen 独立审计模式（delegate_task + OpenRouter） |
| `references/qwen-audit-20260614.md` | 2026-06-14 Qwen 审计完整记录与安全整改 |
| `references/acceptance-test-protocol.md` | Expert-Delegation 验收测试协议（7 项测试矩阵） |
| `references/acceptance-test-results-20260614.md` | 2026-06-14 验收测试结果（7/7 通过，Qwen 审计） |

## 已知陷阱

| 陷阱 | 表现 | 修复 |
|------|------|------|
| **上下文污染 / 话题漂移** | 用户说"记忆错乱"、"又开始回复之前的问题了"——agent 在回复当前消息时带出了上一个任务或之前对话的内容 | 以用户当前消息为唯一锚点。如果新消息与旧话题无关，不要把旧内容卷进来。不要"顺便"继续之前的话题 |
| `***` 三引号语法错误 | SyntaxError | 用 `startswith("PREFIX")` 匹配 |
| SOCKS5 代理阻断 | urllib RemoteDisconnected | 临时清空代理环境变量 |
| Terminal 输出打码 | API key 显示为 `***` | 用 `wc -c` 或从文件读实际值 |
| 专家结果格式异常 | JSON 解析失败 | try/except + 原始输出回退 |
| **evolution_log 被覆盖** | write_file 覆盖了历史日志 | evolution_log.md 只能 append，不能用 write_file。用 `>> ` 追加 |
