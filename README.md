# Supabase 中文入门教程（静态站点）

结构与 [wechat-clawbot-render-tutorial](../wechat-clawbot-render-tutorial) 相同：`index.html` + `styles/main.css`，可部署到 Render 静态站点或任意静态托管。

## 文件说明

| 文件 | 说明 |
|------|------|
| [`index.html`](index.html) | 教程正文（简体中文） |
| [`styles/main.css`](styles/main.css) | 页面样式（深色主题） |
| [`render.yaml`](render.yaml) | Render Blueprint：`runtime: static`，发布目录为仓库根目录 |

## 本地预览

在项目根目录执行：

```bash
python -m http.server 8080
```

浏览器访问 `http://127.0.0.1:8080/`。

## 维护

- 更新教程内容：编辑 `index.html`。
- 调整样式：编辑 `styles/main.css`。

官方文档：<https://supabase.com/docs>
