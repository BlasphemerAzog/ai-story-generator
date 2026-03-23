# AI Story Generator - Cloudflare Pages 部署指南

## 部署步骤

### 方法一：通过 GitHub 自动部署（推荐）

1. **创建 GitHub 仓库**
   - 登录 GitHub (github.com)
   - 创建新仓库，命名为 `ai-story-generator`
   - 把 `ai-story-generator` 文件夹里的内容推送到仓库

2. **连接 Cloudflare Pages**
   - 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
   - 点击左侧 **Workers & Pages** → **创建应用程序** → **Pages** → **连接到 Git**
   - 选择你创建的 GitHub 仓库
   - 构建命令留空
   - 构建输出目录填 `/`（根目录）
   - 点击**保存并部署**

3. **完成！**
   - 部署完成后，你会获得一个 `.pages.dev` 域名
   - 例如：`ai-story-generator.pages.dev`

### 方法二：直接上传文件

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 点击左侧 **Workers & Pages** → **创建应用程序** → **Pages** → **直接上传**
3. 把 `index.html` 拖进去
4. 完成！

---

## 部署后的操作

1. **绑定自定义域名（可选）**
   - 购买域名后，在 Cloudflare Pages 设置中点击"自定义域"
   - 按照提示添加域名即可

2. **更新 SEO 配置**
   - 部署完成后，获取你的 `.pages.dev` 域名
   - 打开 `index.html`，取消注释并更新以下内容：
     - `<link rel="canonical" href="https://你的域名/">`
     - Open Graph 的 `og:url`
     - Hreflang 的各个链接
     - Schema.org 的 `url`

---

## 常见问题

**Q: Cloudflare Pages 收费吗？**
A: 免费！每月 500 分钟构建时间，無限流量。

**Q: 可以用国内域名吗？**
A: 可以，但需要备案。如果用国内域名，建议用 Vercel 或腾讯云。

**Q: 网站加载速度快吗？**
A: Cloudflare 全球 CDN，速度很快。
