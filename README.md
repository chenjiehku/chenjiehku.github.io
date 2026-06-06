# 个人主页(al-folio 学术风 · 纯静态)

复刻自 [al-folio](https://github.com/alshedivat/al-folio) 学术主题的**纯静态**单页:
不需要 Jekyll、不需要构建,push 到 GitHub Pages 直接出页面。

## 文件结构

```
homepage/
├── index.html              # 全部内容 + 自定义样式都在这里
├── README.md
└── assets/css/
    ├── main.css            # al-folio 核心样式(主题色 #003f88 在这里)
    └── bootstrap.min.css   # 栅格/表格/按钮等基础样式
```

> 外部依赖仅 3 个 CDN:FontAwesome(联系方式图标)、Inter + Playfair Display 字体。
> 联网即可加载;离线打开时图标/字体可能不显示。

## 页面包含的板块(都在 index.html 里改)

- **姓名**:`post-title` 里的英文名 / 中文名
- **简介**:`clearfix` 段落 + 研究方向列表
- **联系方式**:`contact-list`(邮箱、Google Scholar)
- **招聘**:`We are hiring` 那段
- **标语**:`quote-container` 居中横线区
- **News / Working Experience / Education Experience**:三个日期表格(`<th>日期</th><td>内容</td>`)
- **Selected Publications**:`ol.bibliography` 里每个 `<li>` 一篇,含年份角标、题目、作者、出处、右侧 PDF/官方链接

## 常用改法

- 想加一篇论文/一条 News:复制一个已有的 `<li>` / `<tr>` 改内容即可
- 公司名 / 职务想用 Playfair 加粗:套 `<span class="company">…</span>`
- 正文里的链接默认是紫红加粗(`.post a`),论文里的按钮是描边框(`.pub-links a.btn`)
- 换主题色:改 `assets/css/main.css` 里的 `--global-theme-color`(默认 `#003f88`)

## 本地预览

```bash
cd /Users/cybrix/Downloads/homepage
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000(用本地服务器,图标/字体最准)
```

## 部署到 GitHub Pages

### 推荐:作为主站 `用户名.github.io`

```bash
cd /Users/cybrix/Downloads/homepage
git init
git add .
git commit -m "init: personal homepage"
git branch -M main
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```

1–2 分钟后访问 `https://你的用户名.github.io` 即可(这种命名的仓库默认自动开 Pages,无需配置)。

### 或:普通仓库子站

push 到任意仓库后,Settings → Pages → Source 选 `main` 分支 `/ (root)` → Save,
访问 `https://你的用户名.github.io/仓库名/`。

## 以后更新

```bash
git add . && git commit -m "update" && git push
```

push 完 GitHub Pages 自动重新发布。
