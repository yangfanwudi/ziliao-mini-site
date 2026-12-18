# ExamFlow 资料小程序 · 介绍站（WIP）

[ExamFlow](https://exam.vocabfan.online/) 是一款**开发中的微信考培刷题小程序**：试卷自动切片入库、
AI 变造命题 + 双盲校验、错题本与「一键举一反三」。本仓库是它的纯静态介绍站（GitHub Pages 托管），
不含任何后端代码——后端与小程序本体见应用仓库 `资料小程序（正在做）`。

## 在线地址

| 页面 | 地址 |
| --- | --- |
| 首页（项目介绍） | <https://exam.vocabfan.online/> |
| 反馈与建议 | <https://exam.vocabfan.online/feedback.html> |
| 隐私政策 | <https://exam.vocabfan.online/privacy.html> |
| 关于本站 | <https://exam.vocabfan.online/about.html> |
| 全部作品导航 | <https://hub.vocabfan.online/> |

## 截图

| 桌面（1280×800） | 移动（390×844，微信小程序视口等价） |
| --- | --- |
| ![首页桌面](https://cdn.jsdelivr.net/gh/yangfanwudi/ziliao-mini-site@a44cbc52777ef65e787bf1c836b3750263d811c4/assets/readme-home-desktop.png) | ![首页移动](https://cdn.jsdelivr.net/gh/yangfanwudi/ziliao-mini-site@a44cbc52777ef65e787bf1c836b3750263d811c4/assets/readme-home-mobile.png) |

反馈页：![反馈页桌面](https://cdn.jsdelivr.net/gh/yangfanwudi/ziliao-mini-site@a44cbc52777ef65e787bf1c836b3750263d811c4/assets/readme-feedback-desktop.png)

截图为 2026-12-03 用 Chrome DevTools Protocol（headless，`Emulation.setDeviceMetricsOverride`
移动仿真）对本仓内容渲染后截取的真实页面，非设计稿。

## 当前状态：WIP，全站 noindex

站点处于产品上线前的介绍页状态，应用本体（小程序）**尚未发布**。按产品策略：

- 所有页面带 `<meta name="robots" content="noindex,follow">`，不参与搜索引擎索引；
- 不投放广告（`ads.txt` 已于 2026-12-03 移除，隐私政策写明「本站目前不展示广告」）；
- 因此本站未提供 `sitemap.xml`，`robots.txt` 亦无 Sitemap 行（避免对 noindex 页面提交 sitemap）。

**上线时恢复索引**（三步）：

1. 删除四个页面 `<head>` 中的 `<meta name="robots" content="noindex,follow">`（`404.html` 保留 noindex）；
2. 恢复 `sitemap.xml`（URL 列表：`/`、`/feedback.html`、`/privacy.html`、`/about.html`）；
3. 在 `robots.txt` 末尾追加 `Sitemap: https://exam.vocabfan.online/sitemap.xml`。

## 本地预览

无构建步骤。直接双击 `index.html` 可打开；或起本地服务：

```bash
python -m http.server 8321
# 打开 http://127.0.0.1:8321/
```

## 目录结构

```
├── index.html            # 首页：能力介绍、流水线、题库样例、开发状态、技术栈（中英双语）
├── feedback.html         # 反馈页：QQ 邮箱 / Gmail 网页写信 / GitHub Issues
├── privacy.html          # 隐私政策（中英双语 8 条）
├── about.html            # 关于本站
├── 404.html              # GitHub Pages 自定义 404（返回首页 / 反馈入口）
├── robots.txt            # Allow 全部 + noindex 说明注释
├── CNAME                 # exam.vocabfan.online
├── favicon.ico           # 16+32 双尺寸 ICO（品牌渐变 + E）
├── favicon.svg           # 矢量版
├── apple-touch-icon.png  # 180×180
└── assets/
    ├── og-cover.jpg      # OG 分享图 1024×683
    ├── readme-home-desktop.png
    ├── readme-home-mobile.png
    └── readme-feedback-desktop.png
```

## 质量基线（2026-12-03，lighthouse@12 本地实测）

四页（移动仿真 `--form-factor=mobile --screenEmulation.mobile=true`）：

| 类别 | 首页 | 反馈 | 隐私 | 关于 |
| --- | --- | --- | --- | --- |
| Performance | 100 | 100 | 100 | 100 |
| Accessibility | 100 | 100 | 100 | 100 |
| Best Practices | 100 | 100 | 100 | 100 |
| SEO | 66* | 66* | 66* | 66* |

\* SEO 低分来自 `is-crawlable` 一项：全站 noindex 是本阶段有意策略（见上文「上线时恢复索引」），
恢复索引后该项即回满。其余 SEO 项（title/description/robots.txt/canonical/link-text）全部通过。

无障碍要点：正文色 ≥4.5:1（`--ink-3` #626E80、amber #B54708、green #0E6B3F），标题层级 h1→h3
连续，语言切换按钮 aria-label 含可见文本「EN」，正文链接带下划线，页脚链接点击区域 ≥24px。

## 部署

GitHub Pages 从本仓库 `main` 分支发布，自定义域名由 `CNAME`（exam.vocabfan.online）指定；
DNS 与发布由作者手动操作，本仓库不含部署脚本。修改后 push 即生效。

## 反馈

- GitHub Issues: <https://github.com/yangfanwudi/ziliao-mini-site/issues>
- 邮箱：898249759@qq.com（主题以【资料小程序】开头会被自动星标）或 yangfan.070312@gmail.com

## 版权与许可

代码按 [MIT License](LICENSE) 发布，Copyright (c) 2026 yangfanwudi。

页面中展示的题目样例与题量统计来自题库真实数据；题库导入的开源数据集
（LogiQA、GAOKAO-Bench、CMMLU 等）版权归各自原作者所有，遵循其原始许可证条款，
此处仅作来源标注与演示用途。

## 变更记录

- 2026-12-03：全站 noindex（WIP 策略）；canonical/og:url/og:image/robots.txt 统一切换到
  `exam.vocabfan.online` 实服务域名，消除 gh-pages 301；补齐四页 OG/Twitter 与 theme-color；
  新增 favicon 三件套与 404 页；按 WCAG AA 修对比度、触摸目标、标题层级与 aria-label；
  移除 `ads.txt`（不接广告口径对齐）；补 README/LICENSE 与真实截图。
