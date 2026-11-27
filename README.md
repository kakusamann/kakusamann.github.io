# 郭钰东 · 个人主页

纯静态单页个人学术主页，无构建依赖，直接托管在 GitHub Pages 即可访问。页面内容：期刊论文 11 篇、发明专利申请 3 项、关键竞赛与荣誉、技能证书与工具方法。

## 文件结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面本体（样式、交互、内容全在这一个文件里） |
| `avatar.jpg` | 首页头像，由简历证件照导出，需与 `index.html` 同目录 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 处理，直接发布静态文件 |
| `论文/`、`专利/`、`证书/` | 本地原始材料，仅用于整理信息，已在 `.gitignore` 中排除 |

## 本地预览

双击 `index.html` 用浏览器打开即可；也可以在目录下执行：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 发布到 GitHub Pages

1. 新建仓库（例如 `guo-yudong.github.io`，用此命名可直接作为用户主页域名）。
2. 把 `index.html`、`avatar.jpg`、`.nojekyll` 推到仓库默认分支（`main`）。
3. 仓库 **Settings → Pages → Build and deployment**，Source 选 *Deploy from a branch*，分支选 `main`、目录选 `/ (root)`，保存。
4. 一两分钟后访问 `https://<用户名>.github.io/` 或 `https://<用户名>.github.io/<仓库名>/`。

## 日常更新

- **论文**：复制 `index.html` 中一整段 `<article class="pub">…</article>`，改年份、标题、作者、期刊、要点与 DOI；`data-category` 填 `first`（第一作者/共同一作）或 `coauthor`（合作论文），筛选按钮与总数会自动更新，但卡片右上角的静态数字建议一起改。
- **专利**：复制 `<article class="patent">…</article>`，改名称、申请号、公布号、日期、发明人排序与说明；状态标签用 `<span class="patent-status">`，已授权的可换成 `patent-status is-granted` 并改文案。
- **竞赛/荣誉**：在“关键竞赛与荣誉”的 `<ul class="record-list record-list--two">` 里增删 `<li>`，并同步右上角的“6 项”。
- **证书**：同法编辑“技能证书”列表，并同步“9 项”。
- **头像**：替换同名 `avatar.jpg` 即可（建议竖版 4:5 左右，宽度 700px 上下）。
- **GitHub 链接**：在 `index.html` 首页 `hero-links` 里有一行注释掉的 GitHub 链接，填入主页地址后取消注释。

页面顶部的编目说明与 CSS 分块注释也保留了修改提示，可直接按注释定位。

## 注意

- `郭钰东个人简历 2026.pdf` 含手机号与家庭住址；`证书/` 内含证件扫描件。两者都已在 `.gitignore` 中排除，请勿提交到公开仓库。
- `论文/` 为出版社 PDF 全文，公开发布可能涉及版权，因此页面只链到 DOI 与 Google Scholar，不提供本地 PDF 下载；如需提供，建议先确认各期刊的自存档政策。
- 当前专利信息依据 `专利/` 中的申请公布文本整理，状态为“申请公布”。如已拿到授权公告（`CN…B`），把状态改为“已授权”并补上授权公告号即可。
