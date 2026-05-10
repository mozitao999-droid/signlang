# SignLang Website

GitHub Pages 静态站点。作为 iOS App "SignLang"（中国手语 CSL 翻译）的官网、隐私政策与支持页。

## 页面结构

| 文件 | 用途 |
|---|---|
| `index.html` | 首页 · 功能介绍 + 如何使用 + 快速入口 |
| `vocabulary.html` | **词库页** · 10 个分类、实时搜索、无结果时一键提交词条建议 |
| `support.html` | 支持页 · 可展开的 FAQ + 三类联系入口（词条/Bug/功能） |
| `privacy.html` | 隐私政策 · 含目录锚点，App Store Privacy Policy URL 指向此处 |
| `404.html` | 友好错误页（GitHub Pages 自动使用） |
| `favicon.svg` | 浏览器标签页图标（复用 App Icon 的 ILY 渐变手势） |

## 功能亮点

- 🌓 **自适应深色模式**：`prefers-color-scheme` 自动切换，iOS 夜间阅读不刺眼
- 🔍 **词库即时搜索**：支持汉字和拼音匹配，无结果时主动引导用户反馈
- ♿ **无障碍**：skip-link、focus-visible、语义化标题/地标、aria-live、reduced-motion
- 🔗 **社交分享**：Open Graph / Twitter Card 元数据，微信/推特预览有图有文
- 📮 **低门槛反馈**：所有 mailto 链接预填主题和模板，降低用户反馈成本
- 📱 **移动端优化**：窄屏布局、`theme-color` 状态栏着色

## 本地预览

直接用浏览器打开 `index.html` 即可。或使用任意静态服务器：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 如何发布（零成本，5 分钟）

### 1. 新建 GitHub 仓库

去 https://github.com/new，仓库名随便（推荐 `signlang`），**Public**。

### 2. 本地初始化 + 推送

```bash
cd <项目目录>
git init
git add .
git commit -m "Add signlang website"
git branch -M main
git remote add origin https://github.com/<你的GitHub用户名>/signlang.git
git push -u origin main
```

### 3. 开启 Pages

仓库 → **Settings** → **Pages** → Source 选 **`main` branch** → **`/ (root)`** → **Save**。

2–5 分钟后，站点上线：

```
https://<你的GitHub用户名>.github.io/signlang/
https://<你的GitHub用户名>.github.io/signlang/vocabulary.html
https://<你的GitHub用户名>.github.io/signlang/support.html
https://<你的GitHub用户名>.github.io/signlang/privacy.html
```

### 4. 把这两个 URL 填到 App Store Connect

- **Privacy Policy URL** → `https://<你>.github.io/signlang/privacy.html`
- **Support URL** → `https://<你>.github.io/signlang/support.html`

---

## 词库维护

词库页的词条硬编码在 `vocabulary.html` 的 `<section class="category">` 中，每个词是：

```html
<div class="word" data-name="你好">你好<span class="pinyin">nǐ hǎo</span></div>
```

添加新词：在对应分类的 `.word-grid` 里追加一条即可。搜索脚本会自动同时匹配 `data-name`（汉字）和 `.pinyin`（拼音）。

## 如果想用自定义域名

仓库 Settings → Pages → Custom domain 填你买的域名（如 `signlang.app`），按提示加 DNS CNAME 记录。
