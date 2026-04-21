# AI产品大王

> 一天瑞评一个AI产品 - 用 AI Agent 运营小红书

## 项目愿景

打造一个真正自主的 AI Agent，能够自动完成从产品调研，文案生成、图片制作到小红书发布的全流程，无需人工干预。

## 核心功能

- 🤖 **AI 产品调研** - 自动搜索和分析 AI 产品信息
- ✍️ **文案生成** - 锐评风格、有观点、有立场
- 🎨 **图片制作** - 自动生成小红书风格配图
- 📤 **自动化发布** - MCP 接口直发小红书
- ⏰ **定时任务** - 每日自动发现并发布内容

## 技术架构

```
用户输入目标（如：调研 Stitch）
        ↓
  Hermes Agent (M2.7 MiniMax)
        ↓
    自主规划执行流程
        ↓
├── 产品调研（Web Search）
├── 文案撰写（锐评风格）
├── 图片生成（PIL）
└── 小红书发布（xiaohongshu-mcp）

        ↓
   自动追踪效果并优化
```

## 技术栈

| 组件 | 说明 |
|------|------|
| **Hermes Agent** | Nous Research 的自主学习 AI Agent |
| **M2.7 MiniMax** | 内容生成的 LLM 模型 |
| **xiaohongshu-mcp** | 小红书 MCP 服务端 |
| **PIL/Pillow** | 图片生成 |

## 内容风格

### 系列定位

- **系列名**：一天瑞评一个AI产品
- **风格**：锐评、有观点、不装、不和稀泥
- **结构**：结论先行 → 优缺点对比 → 明确判断

### 配图规格

- 尺寸：1242 × 1660px (3:4比例)
- 风格：深色渐变背景 + 大字体 + 科技感

## 成果展示

| 日期 | 产品 | 标题 | 状态 |
|------|------|------|------|
| 2026-04-20 | Google Stitch | 一天瑞评一个AI产品①｜Google Stitch：原型神器还是PPT玩具？ | ✅ 已发布 |

## 项目结构

```
AI产品大王/
├── content/
│   ├── drafts/               # 草稿
│   │   └── {产品}_{日期}/
│   │       ├── metadata.json   # 元数据
│   │       ├── title.txt       # 标题
│   │       ├── content.md     # 正文
│   │       ├── hashtags.txt   # Hashtag
│   │       └── images/        # 配图
│   ├── published/             # 已发布
│   └── templates/             # 模板
├── docs/                      # 规范文档
└── docker-compose.yml         # MCP 服务配置
```

## 快速开始

### 1. 环境要求

- macOS (Apple Silicon)
- Python 3.11+
- Node.js 22+

### 2. 安装 xiaohongshu-mcp

```bash
# 下载
curl -L "https://github.com/xpzouying/xiaohongshu-mcp/releases/latest/download/xiaohongshu-mcp-darwin-arm64.tar.gz" -o xiaohongshu-mcp.tar.gz
tar -xzf xiaohongshu-mcp.tar.gz

# 登录
./xiaohongshu-login-darwin-arm64 -bin "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

# 启动服务
./xiaohongshu-mcp-darwin-arm64 -bin "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```

### 3. 使用示例

```bash
# 一句话让 Agent 完成调研+发布
hermes chat "帮我调研 Google Stitch，生成小红书锐评文案并发布"
```

## 未来规划

- [ ] 自动化流程（一句话完成整篇帖子）
- [ ] 定时发布（每日自动发）
- [ ] 效果追踪（分析帖子数据）
- [ ] 多平台支持（小红书+即刻+微信公众号）
- [ ] 自我学习（根据反馈调整文案风格）

## 联系方式

- **GitHub**: [ipandas111](https://github.com/ipandas111)
- **小红书**: AI产品大王

## License

MIT
