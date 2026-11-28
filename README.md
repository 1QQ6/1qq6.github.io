# Wang Yiqing 的个人手记

这是为 `https://1qq6.github.io` 准备的中文博客，使用 GitHub Pages 内置的 Jekyll 发布。

界面基于 Mark Otto 的 [Hyde](https://github.com/poole/hyde/tree/7c7f7550898e081264d255ef429a134fb00c72a8) 模板。`assets/hyde/` 保存原版样式和 MIT 许可，`assets/style.css` 管理本站的配色、排版和移动端布局。Instrument Sans 字体和它的开放字体许可保存在 `assets/type/`。

## 写下一篇

在 GitHub 仓库打开 `_posts`，选择 **Add file → Create new file**，用 `年-月-日-英文短名.md` 命名，例如 `2026-11-29-second-note.md`。使用实际发布日期，开头照下面填写，空行之后写正文。

```markdown
---
title: 第二篇手记
description: 用一句话介绍这篇文章。
---

这里开始写正文。
```

提交到 `main` 后，GitHub Pages 会更新博客首页、文章页和订阅源。欢迎文章可以直接编辑或替换。

## 首次发布

在有管理权限的 `1QQ6/1qq6.github.io` 公开仓库中，将本站文件放在 `main` 分支根目录。在 **Settings → Pages → Build and deployment** 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，然后保存。部署成功后，Pages 设置页会显示公开网址。
