# Cinesolitude

474 部电影、剧集与纪录片的只读海报墙与详情页，部署在 GitHub Pages：
<https://dawnow.github.io/cinesolitude/>

## 仓库结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 整个站点（海报墙、详情、评分、搜索），数据内嵌于页面 |
| `assets.tar.b64.part01` – `part04` | 二进制资源的 base64 分片（每片 ≤ 10 MB 文本） |
| `.github/workflows/pages.yml` | 解码分片、校验完整性并发布到 GitHub Pages |

二进制资源不以原文件形式存放在仓库里，而是打包成一个 tar 再 base64
分片存放。tar 内含完整的 `assets/` 目录：

- `assets/posters/0.webp` – `473.webp`：474 部作品的海报，每部一档
- `assets/amstelvar-latin.woff2`：拉丁与数字字体
- `assets/douban-logo.png`：豆瓣出处图标

`assets.tar` 的 SHA-256 为
`6ea534763893880f2cd86330b1d5b5cf72d4fd094c381f8363c296bebd498077`，
工作流解码后会先校验该哈希，再核对海报数量与字体、logo 是否齐全，
全部通过才发布。

## 部署

推送到 `main` 分支即触发 `.github/workflows/pages.yml`：它把分片按序
拼接、base64 解码还原出 `assets/`，与 `index.html` 一起组成 `_site/`，
再经 `actions/configure-pages`（`enablement: true`，首次运行自动开启
Pages）、`actions/upload-pages-artifact` 与 `actions/deploy-pages` 发布。
分片与本说明不会进入发布产物。

## 本地预览

```sh
cat assets.tar.b64.part01 assets.tar.b64.part02 assets.tar.b64.part03 assets.tar.b64.part04 \
  | base64 -d > assets.tar
tar -xf assets.tar
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 更新内容

站点内容是静态快照。更新时替换 `index.html`，并按同样方式重新打包
`assets/`、重新分片，同时更新工作流与本说明中的 SHA-256。
