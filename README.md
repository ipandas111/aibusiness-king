# XHS Agent - 小红书 AI 产品自动化发布系统

> 一天瑞评一个AI产品 - 用 AI Agent 自动化运营小红书账号

## 项目概述

基于 Hermes Agent + xiaohongshu-mcp 的小红书内容自动化发布系统，实现从产品调研、文案生成、图片制作到发布的全流程自动化。

**核心功能**：
- 🤖 AI 产品调研与文案生成
- 🎨 批量图片自动化制作
- 📤 小红书 MCP API 自动化发布
- 📅 定时任务支持

## 技术架构

```
用户（想法）
    ↓
Hermes Agent (M2.7 MiniMax)
    ↓
├── 产品调研（Web Search）
├── 文案生成（锐评风格）
├── 图片制作（PIL）
    ↓
xiaohongshu-mcp (端口 18060)
    ↓
小红书平台
```

## 技术栈

| 组件 | 说明 |
|------|------|
| **Hermes Agent** | Nous Research 的自主学习 AI Agent |
| **M2.7 MiniMax** | 内容生成的 LLM 模型 |
| **xiaohongshu-mcp** | 小红书 MCP 服务端 (xpzouying/xiaohongshu-mcp) |
| **PIL/Pillow** | 图片生成 |

## 内容规范

### 系列定位

- **系列名**：一天瑞评一个AI产品
- **风格**：锐评、有观点、直接
- **结构**：结论先行 + 优缺点对比 + 明确判断

### 每篇帖子结构

1. 封面图
2. 产品概述
3. 核心亮点（香在哪）
4. 致命缺点（真坑）
5. 适合人群
6. 我的判断
7. 结尾互动

### 配图规格

- 尺寸：1242 × 1660px (3:4比例)
- 风格：深色渐变背景 + 大字体标题 + 科技感

## 文件结构

```
XHS_Agent/
├── content/
│   ├── drafts/               # 草稿
│   │   └── {序号}_{产品}_{日期}/
│   │       ├── metadata.json   # 元数据
│   │       ├── title.txt       # 标题
│   │       ├── content.md     # 正文
│   │       ├── hashtags.txt   # Hashtag
│   │       └── images/        # 配图
│   ├── published/             # 已发布
│   └── templates/             # 模板
├── images/                    # 图片资源
├── data/                      # MCP 数据
├── docs/                      # 规范文档
└── docker-compose.yml         # MCP 服务
```

## 快速开始

### 1. 环境要求

- macOS (Apple Silicon)
- Docker (可选)
- Python 3.11+
- Node.js 22+

### 2. 安装 xiaohongshu-mcp

```bash
# 下载二进制
curl -L "https://github.com/xpzouying/xiaohongshu-mcp/releases/latest/download/xiaohongshu-mcp-darwin-arm64.tar.gz" -o xiaohongshu-mcp.tar.gz
tar -xzf xiaohongshu-mcp.tar.gz

# 扫码登录
./xiaohongshu-login-darwin-arm64 -bin "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

# 启动服务
./xiaohongshu-mcp-darwin-arm64 -bin "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```

### 3. 配置 Hermes Agent

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  xiaohongshu:
    url: http://localhost:18060/mcp
```

### 4. 开始使用

```bash
# 调研产品并生成文案
hermes chat "调研 Stitch AI 产品，生成小红书文案"

# 发布帖子
hermes chat "发布帖子到小红书"
```

## 成果展示

### 已发布帖子

| 日期 | 产品 | 标题 | 状态 |
|------|------|------|------|
| 2026-04-20 | Google Stitch | 一天瑞评一个AI产品①｜Google Stitch：原型神器还是PPT玩具？ | ✅ 已发布 |

## 联系方式

- **GitHub**: [ipandas111](https://github.com/ipandas111)
- **小红书**: AI产品账号

## License

MIT
