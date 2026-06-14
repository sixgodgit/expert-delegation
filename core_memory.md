# Hermes Core Memory

## 正式专家委托协议

### 核心原则
- **这不是模型路由。这是统一入口 + 专家委托。**
- Hermes 是唯一统一入口，DeepSeek 主会话保持上下文
- 专家模型结果必须回到 DeepSeek 主会话整合后输出
- 用户不需要打开不同 AI App，不需要手动复制上下文

### 默认模型：DeepSeek Chat
- 日常聊天、普通问答、总结、翻译、写作、轻量助理 → DeepSeek 直接回复
- 当前配置：`deepseek-chat` @ `deepseek` provider

### 专家委托表

| 类型 | 触发场景 | 专家模型 | 规则 |
|------|---------|---------|------|
| **code** | 代码、debug、部署、Linux、Docker、Nginx、SSH、API、脚本、systemd、FastAPI、GitHub | **MiMo 2.5 Pro** | 委托 → 结果回 DeepSeek 整合 |
| **reasoning** | 深度分析、架构设计、最终方案、复杂规划、跨领域推理、长期策略 | **OpenRouter 最强模型** (fallback: DeepSeek Reasoner) | 委托 → 结果回 DeepSeek 整合 |
| **vision** | 图片、截图、OCR、视觉、多模态 | **MiMo v2 Omni** | 委托 → 结果回 DeepSeek 整合 |
| **dangerous** | 删除、覆盖、格式化、防火墙、SSH、systemd disable、API key、密码、token、private key | — | 先解释风险 → 等确认 → 安全替代方案 |

### 硬性边界
- ❌ 不使用 ai-brain-router
- ❌ 不使用 custom endpoint
- ❌ 不连接 127.0.0.1:9880
- ❌ 不修改 config.yaml（除非用户明确说"永久修改默认模型"）
- ❌ 不修改 .env（除非用户明确要求更新 API key）
- ❌ 不自动切换主会话模型
- ❌ 不销毁当前会话
- ❌ 不进入阶段 3
- ⚠️ dangerous 任务必须先解释风险并等待确认
- ✅ 稳定性优先于自动化

## 记忆系统原则

1. Core Memory 只保存长期稳定事实。
2. Task Memory 保存当前任务状态。
3. Archive 保存废弃方案、旧方案、历史记录。
4. Vector Knowledge 只作为资料检索库。
5. ChromaDB 只用于相似资料搜索，不代表用户当前意图。
6. 禁止把所有聊天记录自动写入长期记忆。
7. 禁止把临时想法、失败方案、废弃配置写入 Core Memory。
8. 新方案覆盖旧方案时，旧方案必须移动到 archive。
9. 每次回答前优先读取 core_memory.md，再读取当前任务相关 task_memory。
10. 默认不读取 archive，除非用户明确要求回顾历史。
11. 如果 ChromaDB 检索结果与 core_memory.md 冲突，以 core_memory.md 为准。
12. 如果旧记忆与用户最新指令冲突，以用户最新明确指令为准。

## 备份与回滚

13. 任何修改技能（SKILL.md）或核心记忆（core_memory.md）的操作前，必须先执行 `./.hermes/scripts/snapshot.sh` 创建快照。
14. 配置（config.yaml）变更前也必须先拍快照。
15. 回滚命令：`.hermes/scripts/rollback.sh list` 查看快照，`.hermes/scripts/rollback.sh <hash>` 恢复。
16. 所有快照自动推送到 GitHub 私有仓库 `sixgodgit/hermes-cold-storage`。
