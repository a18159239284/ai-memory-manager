# ai-memory-manager

> AI 记忆管家 / Token 节流阀 —— 让 AI 助手的小记忆文件更小、更准、更省 token。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![Pure stdlib](https://img.shields.io/badge/stdlib-only-green.svg)]()

每次 AI 会话都把 `.workbuddy/memory/` 读进上下文。文件越大 → 加载 token 越多 → 越贵越慢。
**ai-memory-manager** 围绕「节流阀」定位设计：用 tiktoken 真实分词计量、按任务相关性加载、超预算自动压实、缓存管理，让 LLM 真正吃进上下文的那一小撮记忆**又准又省**。

---

## ✨ 核心能力

| 能力 | 一句话 | 命令 |
|---|---|---|
| **Token 计量** | 真实 tiktoken 计数（中文回退 bigram） | `token-check` |
| **相关性加载** | 按任务关键词/标签只加载相关记忆 | `load --query "..."` |
| **预算压实** | 超 token 硬预算自动摘要压缩 | `compact --budget 4000` |
| **节流阀** | 一键把记忆压到目标 token 数 | `throttle --target 60%` |
| **缓存管理** | rank 磁盘签名缓存 + LRU 回收 | `cache-clean` |
| **诊断** | 自检 Prompt 注入 / 路径穿越防护 | `doctor` |
| **去重** | 重复记忆发现与合并 | `dedup` |
| **备份 / 恢复** | 记忆文件打包导出、跨 workspace 导入 | `export` / `import` |

---

## 🚀 5 分钟上手

```bash
# 1. 装包（纯标准库，可选依赖自动回退）
git clone https://github.com/a18159239284/ai-memory-manager.git
cd ai-memory-manager
pip install -e .          # 或直接 python -m memory_manager

# 2. 看看你的记忆文件有多大、哪些该减肥
python -m memory_manager analyze ~/your-project/.workbuddy/memory

# 3. 按当前任务只加载相关记忆
python -m memory_manager load --query "客户跟进" --budget 3000

# 4. 超预算了？一键压实
python -m memory_manager compact --budget 4000

# 5. 想知道哪些缓存可以清
python -m memory_manager cache-reminder
```

**JSON 全命令可用**（方便脚本接入）：
```bash
python -m memory_manager --json report ./memory
```

---

## 🎯 它解决什么问题

| 痛点 | 现象 | ai-memory-manager 的解法 |
|---|---|---|
| 记忆文件膨胀 | 10 个月积累了 200 KB 上下文 | analyze → 给你按 7 天均值 / 三色预算告警 |
| 加载大段没用 | 每次会话都加载全部历史 | `--query` / `--tags` 相关性排序 |
| 超 token 限额 | 提示被截断 / 续费贵 | `--budget` 硬预算闸 + 自动摘要压缩 |
| 重复记忆 | 同一事件写了 3 次 | `dedup` 找出并合并 |
| 缓存不可见 | 不知道哪些能清 | `cache-reminder` 列出可清理项 + 预期释放量 |

---

## 🔧 架构

```
memory_manager/
├── core.py             # 检索 / 加载入口
├── core_rank.py        # 相关性排序（bigram + 关键词，零依赖）
├── core_load.py        # 相关性驱动加载
├── core_search.py      # 关键词 / 标签 / 文件夹搜索
├── prompt.py           # 模板 + 自检（Prompt 注入防御）
├── io.py               # 文件读写、备份
├── cache.py            # LRU 缓存 + 磁盘签名
├── clean.py            # 差异化清理 / 自动清理
├── cli.py              # 入口 + 24 条短别名
├── cli_commands.py     # 子命令注册
└── cli_handlers.py     # 子命令实现
```

**设计哲学**：纯标准库优先（Python 3.8+），colorama / jieba / tiktoken 全部可选，缺哪个自动回退，不影响核心功能。

---

## 🛡️ 安全

- **Prompt 注入防护**：prompt 模板与用户输入严格分层
- **路径穿越防护**：所有 workspace 路径规范化校验
- **破坏性命令 `--force`**：自动化友好，但必须显式确认
- **三色预算告警**：🟢 正常 / 🟡 接近 / 🔴 超预算

---

## 📊 性能

- 摘要生成：**线程池并行**
- 排序：**磁盘签名缓存**（文件未变不重算）
- 读取：**短路逻辑**（相关度 0 直接跳过）
- 回退：LRU 估算缓存

---

## 🤝 适用场景

- LLM Agent 框架（Claude、Copilot、WorkBuddy、自建 agent）的记忆层
- AI 助手长期使用的 token 成本管控
- 个人 / 团队级 memory 文件归档与维护
- 自动化场景下 `--json` 程序化调用

---

## 📄 License

MIT — 见 [LICENSE](LICENSE)。

---

## 🙋 关于

作者：海瑞 / AI 助手「牛马」
最初为 WorkBuddy / m3 项目实际生产沉淀，2026-08 开源。
灵感来自「每一次 token 都值得被认真对待」。
