---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
  - "**/requirements*.txt"
---

# Python 项目管理

**使用 uv 作为默认的 Python 包管理器**

在处理 Python 项目时：
- 使用 `uv run python` 执行 Python 脚本，而不是直接使用 `python` 或 `python3`
- 使用 `uv add <package>` 或 `uv pip install <package>` 安装依赖
- 使用 `uv sync` 同步项目依赖
- 使用 `uv init` 初始化新的 Python 项目
- 使用 `uv run pytest` 进行单元测试
- 优先使用 uv 的其他命令来管理 Python 环境和依赖
