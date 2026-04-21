# SignLang Website (docs/)

GitHub Pages 静态站点。包含：

- `index.html` — 首页
- `privacy.html` — 隐私政策（App Store 必填的 URL 指向这里）
- `support.html` — 支持页（App Store 必填的 Support URL 指向这里）

## 如何发布（零成本，5 分钟）

### 1. 新建 GitHub 仓库

去 https://github.com/new，仓库名随便（推荐 `signlang`），**Public**。

### 2. 本地初始化 + 推送

```bash
cd /Users/mo/Desktop/signlang-ios-poc/docs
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
https://<你的GitHub用户名>.github.io/signlang/privacy.html
https://<你的GitHub用户名>.github.io/signlang/support.html
```

### 4. 把这两个 URL 填到 App Store Connect

- **Privacy Policy URL** → `https://<你>.github.io/signlang/privacy.html`
- **Support URL** → `https://<你>.github.io/signlang/support.html`

---

## 如果想用自定义域名

仓库 Settings → Pages → Custom domain 填你买的域名（如 `signlang.app`），按提示加 DNS CNAME 记录。
