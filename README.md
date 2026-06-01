# 湾区豪宅看房资料 · 发布到 GitHub Pages

这个文件夹可以整包上传到一个 GitHub 仓库,开启 Pages 后就有一个固定网址。
`index.html` 是入口页,打开网址会自动显示它,点进去选看四份资料。

## 文件
- `index.html` — 入口页(自动作为首页)
- `client_tour.html` — 给客户的看房导览(含路线图)
- `agent_brief.html` — Agent 交互简报(网页版)
- `agent_brief.pdf` — Agent 简报(精修打印版)
- `agent_brief_webview.pdf` — Agent 简报(网页样式导出版)

## 发布步骤(全程网页操作,不用命令行)
1. 登录 github.com → 右上角 **+ → New repository**,起个名字(例如 `home-tour`),选 **Public**,Create。
2. 进仓库 → **Add file → Upload files** → 把这个文件夹里的**所有文件**一起拖进去 → **Commit changes**。
3. 仓库 **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 **main / (root)** → Save。
4. 等 1–2 分钟,页面顶部会出现网址:`https://<你的用户名>.github.io/<仓库名>/`
5. 之后要更新:重复第 2 步上传同名文件覆盖即可(浏览器单个文件上限 25MB)。

## 提醒
- Pages 发布的页面是**公开**的(靠网址不外传算半私密)。
- 价格 / 上市状态 / 学区边界发送前请用 **MLS + 学区官网**逐套核实。
