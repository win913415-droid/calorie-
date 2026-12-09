# 食物热量与每日能量估算器（PWA）

## 文件
- `index.html`：完整应用，包含手机适配、热量计算和安装入口
- `manifest.webmanifest`：PWA 应用信息
- `sw.js`：离线缓存
- `icons/icon.svg`：应用图标

## 本地测试
不要直接双击 `index.html` 测试 PWA。请通过本地 HTTP 服务或 HTTPS 访问。
例如在电脑安装 Python 后，在项目目录运行：
`python -m http.server 8000`
然后浏览器打开 `http://localhost:8000`。

## 部署
将整个目录中的文件和 `icons` 文件夹上传到支持 HTTPS 的静态网站托管服务（例如 GitHub Pages）。
部署后使用 Android Chrome 打开 HTTPS 地址。满足浏览器安装条件时页面会出现“安装到手机”按钮；若未出现，可打开 Chrome 菜单查看“安装应用”或“添加到主屏幕”。

## 注意
- 食物和个人资料保存在当前浏览器的 localStorage，不会自动同步到其他设备。
- Service Worker 仅缓存同源静态资源。更新应用时，将 `sw.js` 中的 `CACHE_NAME` 改为新版本名。
- PWA 安装提示由浏览器决定，不保证所有浏览器都显示网页内安装按钮。
