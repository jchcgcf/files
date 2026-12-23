# 我的文件库（GitHub 网盘 + 下载站）

一个用 GitHub 仓库 + GitHub Pages 做的「个人网盘 + 下载中心」。
文件存在这个仓库里，网页负责展示和下载，零成本、不用服务器、不用数据库。

- 🌐 在线地址：`https://jchcgcf.github.io/files/`
- 📥 下载原理：网页实时读取 `files/` 目录，点「下载」直接走 GitHub 原始文件地址
- ♾️ 容量：仓库建议 1GB 以内，单个文件网页上传 ≤ 25MB，`git push` ≤ 100MB

## 目录结构

```
.
├── index.html      # 网站首页（标题、介绍、样式都在这一个文件里）
├── README.md       # 这份说明
└── files/          # 网盘目录：以后所有文件都放这里
    └── .gitkeep
```

## 怎么上传文件

**方式一：网页拖拽（最简单）**

1. 打开 `https://github.com/jchcgcf/files/upload/main/files`
2. 把文件拖进去（或点 choose your files），一次可以传多个
3. 下方点 `Commit changes`
4. 等 1 分钟左右，刷新网站就能看到

**方式二：手机 GitHub App**

仓库 → `files` 目录 → 右上角 `...` → `Upload files` → 从相册/文件里选。

**方式三：命令行（适合大文件）**

```bash
git clone https://github.com/jchcgcf/files.git
cd files
cp ~/你要传的文件 files/
git add .
git commit -m "add files"
git push
```

## 怎么改网站

直接编辑 `index.html`：

- 改标题：搜 `我的文件库`（`<h1>` 那行）
- 改介绍：搜 `class="intro"` 那一段
- 换仓库：改脚本开头 `const CFG = {...}` 里的 `owner / repo / branch / dir`
- 改颜色：改 `:root` 里的 `--brand`、`--brand-2`

## 注意事项

- 仓库和网站都是**公开**的，任何人都能访问和下载，不要放隐私文件、密码、密钥。
- 单文件上限：网页上传 25MB，命令行 100MB；更大的要用 Git LFS（Pages 对 LFS 支持不好，建议改用别的存储）。
- GitHub Pages 免费额度：站点 ≤ 1GB、月流量约 100GB，个人用足够。
- 不想让人搜到：仓库可在 Settings 里关闭搜索索引，但知道链接的人仍可访问。
