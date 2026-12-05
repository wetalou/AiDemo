# AiDemo：新增 `get_chat_model`（`init_chat_model` 封装）

**目标服务：** `AiDemo`  
**日期：** 2026-12-05  
**类型：** Bounded（公共 LLM 工厂增量）  
**用户选择：** 方案 A（新增封装，保留 `get_chat_openai`）；环境变量与现有百炼通道一致；不改现有 agent

## 背景

项目已有 `app/common/init_llm.py`：

- `get_openai_client()` → `openai.OpenAI`
- `get_chat_openai()` → `langchain_openai.ChatOpenAI`（直接构造）

学习材料（如 `init_chat_model("openai:...", api_key=..., base_url=...)`）使用 LangChain 统一入口 `init_chat_model`。需要在公共层提供对等封装，便于后续 demo / agent 按该风格初始化，同时不打断现有调用方。

## 目标 / 非目标

**目标**

- 在 `app/common/init_llm.py` 新增 `get_chat_model(...)`，内部调用 `langchain.chat_models.init_chat_model`（或等价稳定导入路径）。
- 默认读取与 `get_chat_openai` 相同的配置：`DATA_*` 优先于 `ALI_BAILIAN_*`；缺配置抛 `LlmConfigError`。
- 支持 `model` 传裸模型名（自动加 `openai:` 前缀）或完整 `provider:model` 字符串。
- 保留 `get_chat_openai` / `get_openai_client` 行为不变。

**非目标**

- 不修改 `05_weather_agent.py` 或其他现有 demo / agent。
- 不新增 `CLOSEAI_*` / `DEEPSEEK_*` 专用通道。
- 不改 `.env` 真实密钥；不必为本功能改 `.env.example`（仍用现有百炼变量）。
- 不在本期切换全局默认工厂。

## 决策

1. **落点文件**：仅 `app/common/init_llm.py`。
2. **函数名**：`get_chat_model`（与现有 `get_*` 命名一致）。
3. **配置来源**：复用 `_require_bailian()` + `env_utils.ensure_env_loaded()`。
4. **模型字符串**：
   - `model is None` → 使用 env 中的默认 `MODEL`，并规范为 `openai:{MODEL}`（若已含 `:` 则不再重复加前缀）。
   - 调用方传入不含 `:` 的字符串 → 自动补 `openai:`。
   - 调用方传入已含 `:` 的字符串 → 原样使用。
5. **参数**：`api_key` / `base_url` / `temperature` / `**kwargs` 透传给 `init_chat_model`；缺省 key/url/model 来自 bailian 配置。
6. **错误**：配置缺失时继续抛 `LlmConfigError`（与 `get_chat_openai` 一致）。
7. **依赖**：使用项目已有 LangChain 栈；实现时确认本机可 `from langchain.chat_models import init_chat_model`（若版本差异则采用文档推荐的等价导入，并在实现计划中写明）。

## 接口草图

```python
def get_chat_model(
    *,
    model: str | None = None,
    api_key: str | None = None,
    base_url: str | None = None,
    temperature: float = 0,
    **kwargs: Any,
):
    """返回 init_chat_model 创建的聊天模型（默认 openai 兼容 / 百炼配置）。"""
```

调用示例：

```python
from app.common.init_llm import get_chat_model

llm = get_chat_model(temperature=0)
llm = get_chat_model(model="openai:gpt-5.4-mini")
```

## 验收标准

- `from app.common.init_llm import get_chat_model` 可用。
- 在已配置 `DATA_*` 或 `ALI_BAILIAN_*` 时，`get_chat_model()` 能成功返回模型对象（可 `invoke` 或至少可打印 `profile` / 类型）。
- 缺少关键配置时抛出带中文提示的 `LlmConfigError`。
- 现有 `get_chat_openai` 调用方无需改动即可继续工作。

## 风险与缓解

| 风险 | 缓解 |
| --- | --- |
| LangChain 版本导入路径不一致 | 实现前用本机 Python 验证导入；必要时写清兼容 fallback |
| `init_chat_model` 对自定义 `base_url` 行为与 `ChatOpenAI` 略有差异 | 验收时用同一套 env 做一次最小 invoke / profile 检查 |
