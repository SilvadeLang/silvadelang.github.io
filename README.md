# Silvade / 雪线档案

锡尔维德的个人档案站：设定故事、约稿作品、兽装照片与社媒入口。
Personal archive for Silvade — lore, commissioned artworks, fursuit photos and social links.

- 线上站点 / Live site：https://silvadelang.github.io/
- 手机入口 / Mobile entry：https://silvadelang.github.io/mobile.html
- 版本更新说明 / Version history：[CHANGELOG.md](CHANGELOG.md)

## 版权声明 / Copyright

作品版权归作者所有，仅作展示，禁止转载/商用。
All copyrighted works remain the property of their respective authors. They are shown here for display only — reposting, redistribution and any commercial use are prohibited.

本站版式与代码 © 2026 Silvade（SilvadeLang）。约稿作品版权归各画师 / 摄影师所有，如需使用请先取得授权。
Site layout and code © 2026 Silvade (SilvadeLang). Commissioned artworks remain © their respective artists and photographers; please ask before any reuse.

## 目录结构 / Structure

- `index.html` —— 站点本体（单文件：HTML + CSS + JS）
- `mobile.html` —— 手机竖屏预览壳（手机端打开会自动跳回 `index.html`）
- `assets/hero-silvade.mp4` —— 首页主视觉视频
- `assets/commissions-gallery/` —— 委托稿件（每组 `full/` 大图 + `thumbs/` 缩略图）
- `assets/fursuit-gallery/` —— 兽装照片（同上）
- `assets/fonts/` —— 自托管字体（Inter / Noto Sans SC / Noto Serif SC，OFL 许可，附 LICENSE 文件）
- `favicon.ico` / `favicon-32.png` / `apple-touch-icon.png` —— 站点图标

## 本地维护 / Local maintenance

维护工具、专题笔记、探针、截图和新写的临时脚本统一放在：

```text
E:\Silvade\SilvadeSite\work
```

该目录已加入 `.gitignore`，只用于本地维护，不会上传到 GitHub，也不会随 GitHub Pages 部署。

上传前体检：

```powershell
node E:\Silvade\SilvadeSite\work\check_case.js
```

检查静态引用、文件名大小写、缺图、本机绝对路径残留、`noindex`、`.nojekyll`，以及各相册 `thumbs` / `full` 编号是否连续。

只有新增或修改中文文本时才需要重建字体子集：

```powershell
node E:\Silvade\SilvadeSite\work\fontbuild\collect_chars.js
node E:\Silvade\SilvadeSite\work\fontbuild\make_subsets.js
node E:\Silvade\SilvadeSite\work\fontbuild\check_coverage.js
```

三个步骤依次执行，最后以“中文缺失 0”为准。`make_subsets.js` 会直接覆盖站点 `assets\fonts\` 下的生产字体。

`work\backup_v1.js` 是镜像备份脚本，会删除备份目录中多出来的文件。当前 `dst` 仍指向旧的 `E:\Silvade\SilvadeSite-backup-v2.0`；现阶段正式回退依靠 Git，除非先确认目标目录，否则不要直接运行。

专题笔记：

- `work\silvade-gallery-notes.md`：相册数据结构、封面与裁切规则。
- `work\silvade-hero-video.md`：首页视频规格、压缩参数与替换流程。

## 备注 / Notes

- 站点已加 `noindex`，不会被搜索引擎收录。
- 图片统一压缩后上传：大图长边 ≤ 约 2200px，缩略图长边 ≤ 1000px。
