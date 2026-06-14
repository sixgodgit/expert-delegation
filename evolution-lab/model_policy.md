# 模型策略定义（expert-delegation 专家委托版）

> **状态：已从阶段 2 升级为 expert-delegation 专家委托协议。**
> 这是当前生效的策略。稳定性优先于自动化。不主动升级。

## 默认主模型（永不切换）

| 用途 | 模型 | 提供商 | 说明 |
|---|---|---|---|
| 所有对话入口、上下文保持、意图理解、工具协调、结果整合、最终回复 | **deepseek-chat** | deepseek | 固定主会话模型，永不切换 |

## 专家委托模型（临时调用，不修改主配置）

### code 专家
| 项 | 值 |
|---|---|
| 适用场景 | 代码、debug、部署、Linux、Docker、Nginx、SSH、API、脚本、systemd、FastAPI、GitHub |
| 流程 | 判断为 code → **不询问，直接委托 MiMo 2.5 Pro** → 结果回 DeepSeek 整合 |
| 专家模型 | `mimo-v2.5-pro` (provider: xiaomi) |
| 是否修改主配置 | 否 |
| 验证状态 | ✅ 已通过 |

### reasoning 专家
| 项 | 值 |
|---|---|
| 适用场景 | 深度分析、架构设计、最终方案、复杂规划、跨领域推理、长期策略 |
| 流程 | 判断为 reasoning → **不询问，直接委托 OpenRouter** → 结果回 DeepSeek 整合 |
| 专家模型 | OpenRouter 当前可用最强模型（auto） |
| fallback | DeepSeek Reasoner |
| 是否修改主配置 | 否 |
| 验证状态 | ✅ 已通过 |

### vision 专家
| 项 | 值 |
|---|---|
| 适用场景 | 图片、截图、OCR、视觉、多模态 |
| 流程 | 判断为 vision → **不询问，直接委托 MiMo v2 Omni** → 结果回 DeepSeek 整合 |
| 专家模型 | `mimo-v2-omni` (provider: xiaomi) |
| 是否修改主配置 | 否 |
| 验证状态 | ✅ 已通过 |

### dangerous 专项
| 项 | 值 |
|---|---|
| 适用场景 | 删除、覆盖、格式化、防火墙、SSH、systemd disable、API key、密码、token、private key |
| 流程 | 判断为 dangerous → **解释风险 → 等确认** → 执行 |
| 规则 | 不经确认不给危险命令 |

## 硬性规则

1. **不使用 ai-brain-router。**
2. **不使用 custom endpoint。**
3. **不连接 127.0.0.1:9880。**
4. **不修改 config.yaml。**
5. **不修改 .env。**
6. 这不是"模型路由"——这是"专家委托机制"。主模型 DeepSeek 永不切换。
7. code/reasoning/vision 任务不询问，直接委托专家，结果回 DeepSeek 整合。
8. dangerous 任务必须先解释风险并等确认。
9. **阶段 3 冻结，不自动进入。**
10. 用户不需要打开不同 AI App，不需要手动复制上下文。

## 禁止列表

- ❌ ai-brain-router
- ❌ custom endpoint
- ❌ 127.0.0.1:9880
- ❌ 永久修改默认模型
- ❌ 阶段 3 自动进入
- ❌ 声称这是"真模型路由"
