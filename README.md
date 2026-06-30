# TA Portfolio — GitHub Pages

这是基于你提供的单文件静态站点，可直接用 GitHub Pages 托管（无需构建，使用 Tailwind CDN）。

快速发布步骤：

1. 在 GitHub 上创建一个新仓库（例如 `your-username/portfolio`）。
2. 将此文件夹初始化为 git 仓库并推送到 GitHub：

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/your-username/your-repo.git
git push -u origin main
```

3. 在 GitHub 仓库的 Settings → Pages 中选择 branch `main`、folder `root`，保存即可几分钟后生效。

注意事项：
- 如果你想使用自定义域，请在仓库根目录添加 `CNAME` 文件并在 GitHub Pages 设置中填写你的域名。
- 如果你不想让 GitHub 的 Jekyll 处理静态文件，仓库根目录已包含 `.nojekyll`（已添加）。

需要我帮你：
- 将文件提交并推到 GitHub（需你授权/提供远程仓库地址）
- 添加 `CNAME` 或替换占位文字（如 `[TA NAME]`、联系方式）
