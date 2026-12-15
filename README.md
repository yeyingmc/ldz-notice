# 林地镇 · 宣传栏

林地镇复兴计划（Minecraft）镇区电子宣传栏的静态页面，通过 **GitHub Pages** 发布。

## 页面

| 文件 | 内容 |
|---|---|
| index.html | 镇区导览（镇情概览、七个行政村、镇区主路、公共建筑） |

## 发布

1. 仓库根目录放本目录全部文件（index.html 在最外层）
2. Settings → Pages → Source: **Deploy from a branch** → main / / (root) → Save
3. 等 1–2 分钟，访问 https://<用户名>.github.io/<仓库名>/

## 在游戏内打开

WebDisplays 屏幕：空手 Shift+右键 → 输入上面的网址 → 确认。

- 页面 16:9 固定、overflow:hidden，**不产生滚动条**
- html 与 ody 都设了不透明底色，不会透出屏幕黑底

## 注意

- GitHub Pages 只托管静态页面（HTML/CSS/JS），没有后端
- 免费账号需**公开仓库**才能开 Pages
- 国内访问可能偏慢，若加载慢可换 CDN 或本地服务
