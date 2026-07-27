---
name: wechat-typesetter
description: 微信公众号三风格排版发布技能。提供润承蓝/杂志蓝/刊读蓝三种排版风格，Markdown一键发布到公众号草稿箱。
---

# 微信公众号三风格排版发布

提供三种排版风格，选择风格 → 贴 Markdown → 一键发布到公众号草稿箱。

## 三种风格速览

| 风格 | 文件名 | 适用场景 | 核心特征 |
|------|--------|---------|---------|
| **润承蓝** | `runcheng-blue.css` | 品牌文章·战略发布 | ◆ 蓝底白字标题 / ❀ 花朵分隔符 / 品牌签名 |
| **杂志蓝** | `magazine-blue.css` | 趋势洞察·案例分析 | 浅灰底色 / 大字号蓝色标题 / 大留白 / ● 小标题 |
| **刊读蓝** | `editorial-blue.css` | 深度长文·杂志风 | 灰顶线标题 / 渐变横线分隔 / 渐变引用块 |

### 共同规格

- 正文字号：**15px**
- 段落缩进：**左右 16px**
- 引用块：蓝色左边框
- 加粗文字：蓝色 `#4870ac`
- 编号列表：用 `①②③` 不用 `1. 2. 3.`
- 品牌签名：`14px 斜体居中`
- 章节标题：必须用 `##` 标记（不加 `##` 样式不生效）

---

## 前置条件

### 1. 安装 wenyan-cli

```bash
npm install -g @wenyan-md/cli
```

验证安装：
```bash
wenyan --help
```

### 2. 配置微信公众号 API 凭证

**方式一：环境变量（推荐）**
```bash
export WECHAT_APP_ID=你的AppID
export WECHAT_APP_SECRET=你的AppSecret
```

**方式二：写入凭证文件**
```bash
mkdir -p ~/.config/wenyan-md
echo '{"appId":"你的AppID","appSecret":"你的AppSecret"}' > ~/.config/wenyan-md/credential.json
```

Windows 路径：`C:\Users\<用户名>\AppData\Roaming\wenyan-md\credential.json`

### 3. 配置 IP 白名单

1. 打开 [微信公众平台](https://mp.weixin.qq.com/) → 「开发」→「基本配置」
2. 找到 **IP 白名单**，点「修改」
3. 添加当前公网 IP（查询命令：`curl -s https://api.ipify.org`）
4. 保存，扫码确认

> **注意**：家庭宽带是动态 IP，IP 变化后需重新添加。发布时如报 `40164` 错误，就是 IP 变了，查当前 IP 后更新白名单即可。

---

## Markdown 模板

### 润承蓝模板

```markdown
---
title: 文章标题
cover: https://封面图URL
---

> 导语金句，放在引用块里

<div class="separator">❀</div>

正文段落...**核心观点加粗**...

## ◆ 01 章节标题

正文内容...

① 第一点
② 第二点
③ 第三点

<div class="separator">❀</div>

## ◆ 02 章节标题

正文内容...

<div class="separator">❀</div>

## ◆ 尾声

收尾段落，展望语气...

<div class="brand-sign">——更多商业智慧，请关注 #陈锦源觉醒商业 ——</div>
```

**润承蓝要点：**
- 章节标题用 `## ◆ 01 标题`（◆ 前缀 + `##` 标记）
- 分隔符用 `<div class="separator">❀</div>`
- 结尾签名用 `<div class="brand-sign">...</div>`

### 杂志蓝模板

```markdown
---
title: 文章标题
cover: https://封面图URL
---

> 导语金句，放在引用块里

正文段落...**核心观点加粗**...

## 01 章节标题

正文内容...

### ● 小标题

正文内容...

① 第一点
② 第二点
③ 第三点

## 02 章节标题

正文内容...

## 结语

收尾段落...

<div class="brand-sign">——更多商业智慧，请关注 #陈锦源觉醒商业 ——</div>
```

**杂志蓝要点：**
- 章节标题用 `## 01 标题`（数字编号，无 ◆）
- 小标题用 `### ● 标题`（● 前缀 + `###` 标记）
- 无分隔符，靠大留白分隔章节
- 图注用 `<div class="caption">— 图注文字</div>`

### 刊读蓝模板

```markdown
---
title: 文章标题
cover: https://封面图URL
---

> 导语金句，放在引用块里（带渐变底色）

正文段落...**核心观点加粗**...

### 01.
## 章节标题

正文内容...

正文内容...

① 第一点
② 第二点

<div class="separator">—</div>

### 02.
## 章节标题

正文内容...

## 结语

收尾段落...

<div class="brand-sign">——更多商业智慧，请关注 #陈锦源觉醒商业 ——</div>
```

**刊读蓝要点：**
- 章节标题分两层写：`### 01.`（小字编号）+ `## 章节标题`（大字标题），上方自动带一条浅灰顶线
- 分隔符用 `<div class="separator">—</div>`，渲染为蓝→米黄渐变横线
- 引用块为晨曦山脉渐变底色（深靛蓝→暖沙）
- 加粗文字用深靛蓝 `#1e3a5f`
- 图注用 `<div class="caption">— 图注文字</div>`

---

## 发布命令

### 基本格式

```bash
wenyan publish -f <Markdown文件路径> -c <CSS文件路径> -h solarized-light
```

### 三种风格的具体命令

```bash
# 润承蓝
wenyan publish -f article.md -c themes/runcheng-blue.css -h solarized-light

# 杂志蓝
wenyan publish -f article.md -c themes/magazine-blue.css -h solarized-light

# 刊读蓝
wenyan publish -f article.md -c themes/editorial-blue.css -h solarized-light
```

### 环境变量方式（推荐）

```bash
WECHAT_APP_ID=你的AppID WECHAT_APP_SECRET=你的AppSecret \
wenyan publish -f article.md -c themes/runcheng-blue.css -h solarized-light
```

发布成功后会返回 Media ID，文章进入公众号后台「内容管理 → 草稿箱」。

---

## frontmatter 必填字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `title` | 文章标题（必填） | `留给传统老板的时间，真的不多了` |
| `cover` | 封面图 URL（必填） | `https://example.com/cover.jpg` |

> 封面图建议尺寸 900×383 像素（2.35:1）。如果暂时没有封面图，可用占位图：`https://picsum.photos/900/383`

---

## CSS 自定义类

| CSS 类名 | 用途 | 使用方式 |
|----------|------|---------|
| `.separator` | ❀ 分隔符（润承蓝） | `<div class="separator">❀</div>` |
| `.brand-sign` | 品牌签名（三种通用） | `<div class="brand-sign">——签名内容——</div>` |
| `.caption` | 图注（杂志蓝/刊读蓝） | `<div class="caption">— 图注文字</div>` |

---

## 常见问题

### Q: 发布时报 40164 错误？
**A:** IP 白名单未包含当前公网 IP。运行 `curl -s https://api.ipify.org` 查当前 IP，去公众号后台添加。

### Q: 标题没有蓝色背景（润承蓝）？
**A:** 章节标题必须用 `## ◆ 标题` 格式，不能只写 `◆ 标题` 纯文本。`##` 是 Markdown 标题标记，wenyan 靠它识别标题元素。

### Q: 编号列表显示为 1. 2. 3. 而不是 ①②③？
**A:** 在 Markdown 中直接输入 `①②③` 字符，不要用 Markdown 的有序列表语法 `1. 2. 3.`。

### Q: 封面图不显示？
**A:** 检查 frontmatter 中的 `cover` URL 是否可公开访问。微信公众号只能使用公网可访问的图片 URL。

### Q: 如何预览效果但不发布？
**A:** 用 `render` 命令代替 `publish`：
```bash
wenyan render -f article.md -c themes/runcheng-blue.css -h solarized-light
```
会输出 HTML 源码，可在浏览器中预览。

---

## 文件结构

```
wechat-typesetter/
├── SKILL.md                        # 本文件
├── themes/
│   ├── runcheng-blue.css           # 润承蓝主题
│   ├── magazine-blue.css           # 杂志蓝主题
│   └── editorial-blue.css          # 刊读蓝主题
└── references/
    └── 排版标准.md                  # 详细排版标准文档
```

---

## 风格设计规格

### 润承蓝
- 底色：纯白 `#FFFFFF`
- 行高：1.75
- h2：蓝底白字胶囊，`#4870ac` 背景，17px，圆角4px
- 引用块：浅灰底 `#f6f8fa` + 蓝色左边框
- 分隔符 ❀：居中，不放大
- 段落间距：1em
- 品牌签名：14px 斜体居中 `#5F5E5A`

### 杂志蓝
- 底色：浅灰 `#F7F7F7`
- 行高：1.8（更疏朗）
- h2：蓝色文字，透明底，20px，底部细线 `#e0e0e0`
- 引用块：透明底 + 蓝色左边框
- 分隔符：细线样式（兼容润承蓝模板）
- 段落间距：1.2em（大留白）
- 品牌签名：14px 斜体居中 `#5F5E5A`
- 图注：13px 灰色居中

### 刊读蓝
- 底色：纯白 `#FFFFFF`
- 行高：1.75
- h2：蓝色文字，透明底，18px，Georgia衬线字体，底部2px蓝线
- 引用块：浅灰底 `#f6f8fa` + 蓝色左边框
- 分隔符：细线样式（兼容润承蓝模板）
- 段落间距：1em
- 品牌签名：14px 斜体居中 `#5F5E5A`
- 图注：13px 灰色居中
