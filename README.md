# 林地镇 · 宣传栏

林地镇复兴计划（Minecraft）镇区电子宣传栏的静态页面，通过 **GitHub Pages** 发布。

## 页面

| 文件 | 内容 |
|---|---|
| index.html | 镇区宣传栏：8 条标语轮播 + 滚动字幕 + 时钟（608×352 屏） |
| gate.html | **村委大门顶滚动宣传屏**：单行 LED 走字，16 条党建／乡村振兴标语，黑底红黄字 |
| posters.html | 5:3 公益海报轮播（9 张） |
| genealogy.html | 针叶林村杨氏族谱世系树（788 节点，可折叠） |
| tongcuowei.html | 桐厝围支谱世系树（56 节点） |

## 发布

1. 仓库根目录放本目录全部文件（index.html 在最外层）
2. Settings → Pages → Source: **Deploy from a branch** → main / / (root) → Save
3. 等 1–2 分钟，访问 https://yeyingmc.github.io/ldz-notice/

## 村委大门滚动屏（WebDisplays）

- 地址：**https://yeyingmc.github.io/ldz-notice/gate.html**
- 在村委大门顶用 WebDisplays 拼一块横屏（建议 **宽 9 格 × 高 2 格**，或 12×2、18×3；页面自适应任何比例，字高随屏幕高度走）
- 空手 Shift+右键屏幕 → 输入上面的网址 → 确认
- 屏幕所在位置要有光照（屋顶遮挡会变暗）；页面已设黑底，不会透出屏幕底色
- 不必另做模组：直接用已装的 WebDisplays 内置浏览器即可（同「内置浏览器 mod」）

## 在游戏内打开其他页

WebDisplays 屏幕：空手 Shift+右键 → 输入对应网址 → 确认。

- 页面固定 `overflow:hidden`，**不产生滚动条**
- html 与 body 都设了不透明底色，不会透出屏幕黑底

## 注意

- GitHub Pages 只托管静态页面（HTML/CSS/JS），没有后端
- 免费账号需**公开仓库**才能开 Pages
- 国内访问可能偏慢，若加载慢可换 CDN 或本地服务
