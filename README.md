# 7i7i — AI 开发者 · 个人作品站

单文件网站：`index.html`（内含 CSS + JS，GSAP 走 CDN）。改完推送到 `main`，Vercel 自动部署。

- 玻璃版（本仓库部署）：https://portfolio-glass-yushanchas-projects.vercel.app
- 原版（保留不动，不要覆盖）：https://portfolio-yushanchas-projects.vercel.app

## 给 AI 编辑器（Antigravity / Codex 等）的约束

1. **结构不动**：loader → topbar → menu → hero → playground → chapIntro → chapters(8章) → works → resources → footer。未经站主确认，不增删区块、不重排顺序。
2. **玻璃只放功能层**（Apple HIG Liquid Glass）：顶栏、按钮、菜单是玻璃；内容层（卡片、正文、演示区）用标准材质，不许把玻璃抹到内容上。品牌色放内容层（暖色光晕），玻璃透出颜色。
3. **风格**：苹果极简。墨色 #1d1d1f、底 #f5f5f7、SF/系统字体、大标题半粗（700）负字距、发丝线、留白。样式改动集中在文件内标明的 CSS 区块（LIQUID GLASS / APPLE MINIMAL），方便回滚。
4. **数字必须真实**：不许编造下载量、粉丝数、收入。AI猫咪翻译只写「数百下载、已跑通年费订阅」。
5. **已知 bug（未修，改时注意）**：内联脚本先执行 `gsap.registerPlugin`，GSAP CDN 加载失败会整段报错、loader 卡在 0%。修法是把可用性判断挪到 registerPlugin 之前。
6. 站名 7i7i，定位「AI 开发者 · 用 AI 工具独立开发产品」，邮箱 qyx18397930619@gmail.com。手机号不公开挂站。

## 本地优化流程

```bash
git clone https://github.com/yushancha/7i7i-portfolio.git
# 用 Antigravity / Codex 打开文件夹，改 index.html
git add index.html && git commit -m "优化说明" && git push
# Vercel 自动部署，约 1 分钟后刷新玻璃版链接
```

## 两个站，一个仓库

- 根目录 `index.html` = 玻璃版 → https://portfolio-glass-yushanchas-projects.vercel.app
- `original/index.html` = 原版 → https://portfolio-yushanchas-projects.vercel.app

推送到 `main` 后两个 Vercel 项目自动部署。改哪个站就改对应文件，别改错。
原版推送会直接更新线上原版链接，拿不准的改动先在玻璃版试。
