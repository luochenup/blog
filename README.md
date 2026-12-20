# 落尘up 博客图床

本仓库是 `img.luochenup.cn` 的独立图床源码，由 Vercel 项目 `blog-image` 发布。博客仓库 `luochenup/blog_vue_makers` 只保存文章与站点代码，图片统一在这里维护，不再随博客一起提交。

## 目录与访问路径

| 内容 | 仓库路径 | 访问地址 |
| --- | --- | --- |
| 文章原图、说说配图 | 根目录，如 `essay.webp` | `https://img.luochenup.cn/essay.webp` |
| PicGo 上传 | 根目录（推荐） | `https://img.luochenup.cn/<文件名>` |
| 文章封面（响应式 WebP） | `covers/2026-12-natural-v1/` | `https://img.luochenup.cn/covers/2026-12-natural-v1/<文件名>` |
| 友链头像 | `friends/` | `https://img.luochenup.cn/friends/<文件名>` |
| 站点头像、文章缩略图、封面备用图 | `img/` | `https://img.luochenup.cn/img/<路径>` |

为兼容旧链接，`https://img.luochenup.cn/images/<文件名>` 会在 Vercel 重写为根目录的同名文件（见 `vercel.json`）。旧的 `img.luochenup.cn/PicGo...` 等根路径链接继续有效。

## 新增或更换图片

1. 用 PicGo 的 GitHub 图床上传，配置为仓库 `luochenup/blog`、分支 `main`、存储路径留空、自定义域名 `https://img.luochenup.cn`；或在 GitHub 网页把图片放到上表对应目录。
2. 提交到 `main` 后，Vercel `blog-image` 自动构建并发布，通常一两分钟后生效。
3. 首次使用新文件名；同路径覆盖或同名不同内容可能受 CDN 和浏览器缓存影响。带版本目录的封面 `covers/2026-12-natural-v1/` 设置了一年不可变缓存。
4. 文章使用 `https://img.luochenup.cn/<路径>` 形式的完整地址；也可以在博客目录运行 `pnpm images:cdn https://img.luochenup.cn --dry-run` 核对所有图片链接。

`404.html` 是图床域名专用的未找到页面；`vercel.json` 负责路径重写和缓存头。
