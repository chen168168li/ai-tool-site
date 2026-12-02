# ATEOFUN · AI 工具站

一个纯静态的单页网站，使用原生 HTML / CSS / JavaScript 构建，无外部依赖，可直接部署到 Cloudflare Pages。

## 本地预览

直接双击打开 `index.html`，或在项目目录运行任意静态文件服务器，例如：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 文件说明

- `index.html` — 页面结构与文案
- `styles.css` — 样式与响应式布局
- `script.js` — 移动端菜单、滚动显现、工具搜索

## 部署到 Cloudflare Pages

1. 在 Cloudflare 控制台进入 Workers & Pages，选择 Pages，连接此 GitHub 仓库。
2. 构建设置：Framework preset 选 None，Build command 留空，Build output directory 填 `/`。
3. 部署完成后，在项目 Custom domains 中添加 `ateofun.com`。

正式网址：https://ateofun.com
