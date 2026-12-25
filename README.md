# QZ 游戏馆 · 发布成公网网址

这是一个纯前端静态站点，没有后端、没有数据库，任何静态托管平台都能直接跑。

## 目录结构

```
我的游戏馆-<时间戳>/
├── index.html            首页（游戏列表 + 发布说明）
├── netlify.toml          Netlify 发布配置（已写好，无需改动）
├── README.md             本说明
└── 代码光柱.html          游戏本体，新增游戏继续平级放在这里
```

新增游戏只需两步：把游戏文件放到本站点根目录，再在 `index.html` 顶部的 `GAMES` 数组里加一行（文件名、名称、简介、标签、配色）。首页会自动更新数量与卡片。首页与游戏文件保持同一层，链接用相对路径，本地双击和线上访问都能正常跳转。

## 方式一：Netlify Drop（最快，无需注册账号也能先试）

1. 打开 https://app.netlify.com/drop
2. 把整个 `我的游戏馆-<时间戳>` 文件夹拖进网页。
3. 几十秒后会得到一个形如 `https://随机名.netlify.app` 的网址，全球可访问。
4. 在 Site settings → Change site name 里改成自己想要的名字，例如 `qzy17-games.netlify.app`。

## 方式二：GitHub Pages（免费，配合 Git 版本管理）

1. 在 GitHub 新建一个公开或私有仓库，把整个文件夹内容推上去。
2. 仓库 Settings → Pages → Source 选 `main` 分支根目录 → Save。
3. 得到 `https://用户名.github.io/仓库名/`。

## 方式三：Cloudflare Pages / Vercel

- Cloudflare Pages：Workers & Pages → Create → Pages → Connect to Git（或直接拖拽上传），构建命令留空。
- Vercel：Import Repository 或直接 `npx vercel` 部署整个目录。

## 绑定独属于自己域名的两种做法

1. **平台子域名**（免费）：如 `qzy17.pages.dev`、`qzy17.netlify.app`，改个名就是你的专属网址。
2. **自己买域名**（一年几十元）：在阿里云 / 腾讯云 / Cloudflare Registrar / Namecheap 买 `xxx.com`、`xxx.fun`、`xxx.game` 等，然后把域名的 DNS 指向托管平台给的地址（Netlify、Vercel、Pages 都提供 CNAME/A 记录指引，并在后台添加 Custom domain）。国内服务器域名需要备案，用海外托管平台则不需要备案。

## 本地自测

在项目目录里执行：

```
python -m http.server 8000
```

浏览器打开 http://127.0.0.1:8000 即为线上同款效果；同一 WiFi 下的手机可访问 `http://电脑IP:8000`。

## 进度存储说明

游戏进度保存在玩家自己浏览器的 localStorage 里（键名 `codePillars_v1`），不会上传到任何服务器，也不跨设备同步。换浏览器或清缓存会从头开始。若以后要排行榜、存档同步，需要额外加后端服务。

## 自动部署（GitHub + Netlify 已绑定）

本仓库已与 Netlify 站点绑定，推送 main 分支即触发自动发布，无需手动上传文件：

```
git add -A && git commit -m "说明改了什么" && git push
```

推送后 Netlify 检测到新提交会自动构建发布，同一网址约几十秒后即为新版。
