# 橙子小镇 OrangeCity · 组织首页

橙子小镇（OrangeCity）的官方组织首页，纯静态单文件页面。

## 技术说明

- 单文件 `index.html`，HTML / CSS / 原生 JS 全部内联，**零依赖、零构建**
- 深浅色主题（跟随系统 + 手动切换，localStorage 记忆）
- 响应式布局，适配移动端
- 尊重 `prefers-reduced-motion`

## 本地预览

直接用浏览器打开 `index.html` 即可，不需要起服务。

## 修改内容

所有文案都在 `index.html` 里，搜关键词就能定位：

| 区块 | 搜索关键词 |
| --- | --- |
| 首屏标题与简介 | `hero__lead` |
| 三条信条 | `creed` |
| 在做的事 | `card__ico` |
| 项目区 | `empty` |
| 加入步骤 | `step__n` |
| 页脚联系方式 | `foot__top` |

配色改 CSS 顶部的 `:root` 变量，主色是 `--o-500`。

## 分享卡片

`assets/og-image.png` 是 1200×630 的社交分享图，源文件是 `assets/og-source.html`。
改完源文件后重新生成：

```bash
msedge --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1200,630 --screenshot=assets/og-image.png \
  --virtual-time-budget=3000 "file:///$PWD/assets/og-source.html"
```

## SEO 相关文件

- `sitemap.xml` — 站点地图
- `robots.txt` — 允许全站抓取并指向 sitemap
- `index.html` 头部含 Open Graph、Twitter Card 与 JSON-LD 结构化数据

> 站点已绑定自定义域名 `oct.chengxidaxia.de5.net`（仓库根目录的 `CNAME` 文件）。
> 域名、`canonical`、`og:url`、`og:image`、`sitemap.xml`、`robots.txt` 均已统一为该域名，换域名时需一起改。

## 部署

推送到 `main` 分支后 GitHub Pages 自动发布：

```
git add -A
git commit -m "update homepage"
git push
```

## 联系

- GitHub：<https://github.com/ProtectCity>
- 邮箱：chengxidaxia@outlook.com
