# 微信公众号三风格排版发布 Skill

三种排版风格，选风格 → 贴 Markdown → 一键发布到公众号草稿箱。

## 风格速览

| 风格 | CSS 文件 | 适用场景 | 核心特征 |
|------|----------|---------|---------|
| 润承蓝 | `themes/runcheng-blue.css` | 品牌文章·战略发布 | 蓝底白字标题 / ❀ 分隔符 / 品牌签名 |
| 杂志蓝 | `themes/magazine-blue.css` | 趋势洞察·案例分析 | 浅灰底色 / 大字号蓝色标题 / 大留白 |
| 刊读蓝 | `themes/editorial-blue.css` | 深度长文·行业分析 | 纯白底 / Georgia衬线蓝标题 / 密排阅读 |

## 安装

### 1. 安装 wenyan-cli

```bash
npm install -g @wenyan-md/cli
```

### 2. 配置微信 API 凭证

```bash
export WECHAT_APP_ID=你的AppID
export WECHAT_APP_SECRET=你的AppSecret
```

> ⚠️ 微信公众平台 → 设置 → 公众号设置 → IP白名单，需将运行环境的出口IP加入白名单。

### 3. 放置 Skill 文件

将整个 `wechat-typesetter/` 目录放到 WorkBuddy 的 skills 目录下：

- 用户级：`~/.workbuddy/skills/wechat-typesetter/`
- 项目级：`<workspace>/.workbuddy/skills/wechat-typesetter/`

## 使用

```
帮我用「润承蓝」风格排版发布这篇文章：<贴 Markdown>
```

AI 会自动选择对应 CSS 并调用 wenyan 发布到公众号草稿箱。

## 文件结构

```
wechat-typesetter/
├── SKILL.md                  # AI 技能定义（使用说明+模板+命令）
├── README.md                 # 本文件
├── .gitignore
├── themes/
│   ├── runcheng-blue.css     # 润承蓝主题
│   ├── magazine-blue.css     # 杂志蓝主题
│   └── editorial-blue.css    # 刊读蓝主题
└── references/
    └── 排版标准.md            # 详细排版标准 v1.0
```

## 共同排版规格

- 正文字号：15px
- 段落缩进：左右 16px
- 加粗文字：蓝色 `#4870ac`
- 编号列表：用 ①②③ 不用 1. 2. 3.
- 章节标题：必须用 `##` 标记

## 注意事项

1. **IP白名单**：家庭宽带是动态IP，发布报 `40164` 错误时需去微信公众平台更新白名单
2. **-c 参数**：wenyan 的 `-c` 会完全替换主题CSS，各 CSS 文件已包含完整样式，不需要再传 `-t` 参数
3. **封面图**：Markdown frontmatter 的 `cover` 字段必填
4. **代码高亮**：固定用 `solarized-light`

---

*版本 v1.0 · 2026-07*
