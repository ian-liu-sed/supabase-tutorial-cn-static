# Supabase 中文入门教程（静态站点）

我们的教程网站部署到 render.com [Supabase-CN-tutorial](https://supabase-tutorial-cn-static.onrender.com) ，简洁教程：所有的数据库增删改查，不用执行SQL，直接呼叫MCP解决，包括项目的后端逻辑错误，数据库交换错误，呼叫MCP，能用便宜的Token解决就不要用手。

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
