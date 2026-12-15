# IP 生长局 · 服务官网

单页静态网站，所有样式、脚本与图片均内嵌在 `index.html` 中，无外部依赖。

## 部署

将本目录下的全部文件上传至任意静态托管服务即可，入口为 `index.html`。

- GitHub Pages：仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
- 其他平台：直接拖拽本目录或上传压缩包。

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```
