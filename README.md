# YangZhijieyuanshen.github.io

个人站点集合 · GitHub Pages 托管

## 目录结构

```
/
├── index.html      我的网站（站点选择器，根入口）
├── 我的网站.html    同上，中文文件名副本
├── 404.html        错误路径兜底，内容同选择器
├── .nojekyll       关闭 Jekyll 处理
├── start/          我的起始页（浏览器主页）
│   └── index.html
```

## 访问地址

| 站点 | 地址 |
|---|---|
| 我的网站 | https://yangzhijieyuanshen.github.io/ |
| 我的起始页 | https://yangzhijieyuanshen.github.io/start/ |

## 部署

- 来源：`main` 分支根目录，`Deploy from a branch`
- 纯静态，无构建步骤；推文件即上线
- 新增站点：在根目录建子目录并放入 `index.html`，
  再到 `我的网站.html` 里加一张入口卡片
