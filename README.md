# 林地镇 · 宣传栏

林地镇复兴计划（Minecraft）镇区电子宣传栏的静态页面，通过 **GitHub Pages** 发布。

## 页面

| 文件 | 内容 |
|---|---|
| index.html | 镇区宣传栏：8 条标语轮播 + 滚动字幕 + 时钟（608×352 屏） |
| gate.html | **村委大门顶滚动宣传屏（网页版）**：逐句 LED 走字，16 条党建／乡村振兴标语，可加 URL 参数调模式/速度/停留/间隔 |
| posters.html | 5:3 公益海报轮播（9 张） |
| genealogy.html | 针叶林村杨氏族谱世系树（788 节点，可折叠） |
| tongcuowei.html | 桐厝围支谱世系树（56 节点） |

## 发布

1. 仓库根目录放本目录全部文件（index.html 在最外层）
2. Settings → Pages → Source: **Deploy from a branch** → main / / (root) → Save
3. 等 1–2 分钟，访问 https://yeyingmc.github.io/ldz-notice/

## 村委大门滚动屏（两种都保留）

**① 游戏内方块 mod（不联网、终端控制）**：`AI生成\mod_宣传屏\ldz_ledscreen-1.1.0.jar`

- 新方块「滚动宣传屏」：一整块方形屏模块；在墙上拼满一个矩形（至少 2 块），**空手右键**组装成整屏并弹出「宣传屏终端」
- 新方块「超薄滚动宣传屏」：4/16 格厚的同款滚动屏，贴墙安装；玩法与普通款一致（不可与普通款混拼）
- 终端里填 8 条标语、模式（0滚动不停／1滚到中间停／2静止单句停）、速度、停留、间隔、颜色，保存即生效并同步给整屏所有方块
- 正面自动朝玩家；整屏外围有一圈连接边框，屏面 LED 点阵无缝拼接；字体已加大
- 另有「宣传屏终端连接器」：右键屏绑定，右键空气即可远程打开该屏终端

**② 网页版（WebDisplays 屏）**：https://yeyingmc.github.io/ldz-notice/gate.html

- 同样是逐句 LED 走字，16 条标语循环；可在网址后加参数：`?mode=0/1/2&speed=14&dwell=2&gap=1&color=2`
- WebDisplays 屏空手 Shift+右键填网址

## 在游戏内打开其他页

WebDisplays 屏幕：空手 Shift+右键 → 输入对应网址 → 确认。

- 页面固定 `overflow:hidden`，**不产生滚动条**
- html 与 body 都设了不透明底色，不会透出屏幕黑底

## 注意

- GitHub Pages 只托管静态页面（HTML/CSS/JS），没有后端
- 免费账号需**公开仓库**才能开 Pages
- 国内访问可能偏慢，若加载慢可换 CDN 或本地服务
