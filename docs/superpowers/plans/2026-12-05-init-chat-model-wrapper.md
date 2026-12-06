# get_chat_model (`init_chat_model`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 `app/common/init_llm.py` 新增 `get_chat_model()`，用 LangChain `init_chat_model` 按 `openai:{model}` 风格初始化，复用现有百炼 env，且不改现有 agent。

**Architecture:** 与 `get_chat_openai` 并列的工厂函数；共用 `_require_bailian()`；对裸模型名自动补 `openai:` 前缀后调用 `from langchain.chat_models import init_chat_model`。

**Tech Stack:** Python、`langchain.chat_models.init_chat_model`、现有 `app.common.env_utils`

## Global Constraints

- 只改公共封装；不改 `05_weather_agent.py` 及其他 demo。
- 环境变量：`DATA_*` 优先于 `ALI_BAILIAN_*`（与 `get_chat_openai` 相同）。
- 保留 `get_chat_openai` / `get_openai_client` 行为不变。
- 配置缺失抛 `LlmConfigError`。
- 导入路径已验证：`from langchain.chat_models import init_chat_model`。

---

### Task 1: 实现 `get_chat_model` 并导出

**Files:**
- Modify: `app/common/init_llm.py`
- Modify: `app/common/__init__.py`

**Interfaces:**
- Consumes: `_require_bailian()`, `env_utils.ensure_env_loaded()`, `LlmConfigError`
- Produces: `get_chat_model(*, model: str | None = None, api_key: str | None = None, base_url: str | None = None, temperature: float = 0, **kwargs: Any) -> BaseChatModel`

- [x] **Step 1: 在 `init_llm.py` 增加模型名规范化辅助与 `get_chat_model`**

在 `get_chat_openai` 之后追加：

```python
def _as_provider_model(model: str, *, default_provider: str = "openai") -> str:
    """若未带 provider 前缀，则补成 ``provider:model``。"""
    if ":" in model:
        return model
    return f"{default_provider}:{model}"


def get_chat_model(
    *,
    model: str | None = None,
    api_key: str | None = None,
    base_url: str | None = None,
    temperature: float = 0,
    **kwargs: Any,
):
    """返回 ``init_chat_model`` 创建的聊天模型（默认 openai 兼容 / 百炼配置）。"""
    from langchain.chat_models import init_chat_model

    env_utils.ensure_env_loaded()
    key, url, default_model = _require_bailian()
    resolved = _as_provider_model(model or default_model)
    return init_chat_model(
        model=resolved,
        api_key=api_key or key,
        base_url=base_url or url,
        temperature=temperature,
        **kwargs,
    )
```

- [x] **Step 2: 在 `app/common/__init__.py` 导出 `get_chat_model`**

```python
from app.common.init_llm import get_chat_model, get_chat_openai, get_openai_client

__all__ = [
    "ROOT_DIR",
    "ensure_env_loaded",
    "get_openai_client",
    "get_chat_openai",
    "get_chat_model",
]
```

- [x] **Step 3: 冒烟验证（缺配置与成功构造）**

Run:

```powershell
python -c "from app.common.init_llm import get_chat_model, LlmConfigError; m=get_chat_model(); print(type(m).__name__); print(getattr(m,'profile',None) or 'no-profile')"
```

Expected: 打印模型类名（如 `ChatOpenAI`）；有 profile 则打印，无则 `no-profile`。若 env 未配齐，应抛带中文提示的 `LlmConfigError`。

另验前缀逻辑：

```powershell
python -c "from app.common.init_llm import _as_provider_model; assert _as_provider_model('gpt-x')=='openai:gpt-x'; assert _as_provider_model('openai:gpt-x')=='openai:gpt-x'; print('ok')"
```

Expected: `ok`

- [x] **Step 4: Commit**

```powershell
git add app/common/init_llm.py app/common/__init__.py docs/superpowers/plans/2026-12-05-init-chat-model-wrapper.md
git commit -m "Add get_chat_model wrapper via init_chat_model."
```
