# IP 生长局 · 服务官网

静态网站。样式和脚本内嵌在 `index.html` 中，图片放在 `images/` 目录下随包一起部署；即使浏览器禁用 JavaScript，图片也能直接显示。

## 部署

将本目录下的全部文件（包括 `images/` 文件夹）上传至任意静态托管服务即可，入口为 `index.html`。不要只单独发送 `index.html`。

- GitHub Pages：仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
- 其他平台：直接拖拽本目录或上传压缩包。

## 免费生成在线链接

- Cloudflare Drop（最快，可免注册）：打开 https://www.cloudflare.com/drop/ ，拖入本目录或压缩包，立即获得临时链接；在 60 分钟内点击 Claim 并登录 Cloudflare 即可永久保留。
- Netlify Drop：打开 https://app.netlify.com/drop ，拖入本目录或压缩包即可发布；免费注册并认领后可长期使用。
- GitHub Pages：已配置自动部署，推送 `main` 分支即可更新线上页面。

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```
