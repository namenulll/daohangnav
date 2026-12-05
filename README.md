# 极简导航（GitHub Pages 独立数据版）

## 文件结构
- `index.html`：导航首页与页面逻辑
- `sites.json`：独立网址数据文件，集中管理分类和网站

## 修改网址
打开 `sites.json`，编辑 `sites` 数组。每条记录包含：
- `id`：唯一 ID
- `cat`：分类 ID，必须对应 `categories` 中的某个 `id`
- `name`：网站名称
- `url`：网站完整地址
- `desc`：网站简介

新增分类时，在 `categories` 中添加 `{ "id": "new", "icon": "✧", "name": "新分类" }`，然后把该分类下网址的 `cat` 设为 `new`。

提交 `sites.json` 到 GitHub 后，GitHub Pages 会自动更新。`index.html` 和 `sites.json` 必须在同一个目录。

## 部署
1. 把 `index.html`、`sites.json` 上传到 GitHub 仓库根目录。
2. 仓库 Settings → Pages。
3. Build and deployment 选择 Deploy from a branch。
4. Branch 选 `main`，目录选 `/ (root)`，保存。
5. 等待发布，访问 `https://用户名.github.io/仓库名/`。

## 说明
GitHub Pages 是静态托管，网页无法直接修改 GitHub 上的 `sites.json`。网页里的“添加网址”仅保存在当前浏览器；想让所有访客/设备看到固定网址，请直接编辑 `sites.json` 并提交。
请通过 GitHub Pages 地址访问，不要双击本地 HTML 文件。
