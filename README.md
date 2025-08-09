# 个人主页（Apple Glass 设计）

这是一个单文件静态网站，已准备好一键部署。

## 部署到 GitHub Pages（推荐，免费）
1. 注册并登录 GitHub（如果还没有账号）。
2. 新建一个公开仓库（Public），例如 `my-homepage`。
3. 打开仓库，点击 “Add file” → “Upload files”，把本压缩包里的 **所有文件** 上传上去（至少包含 `index.html`）。
4. 进入仓库 `Settings` → `Pages`：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main / root**
5. 保存后等待 1~2 分钟，页面会显示你的访问链接，格式类似：
   ```
   https://<你的用户名>.github.io/my-homepage/
   ```

> 若你想让网址根目录直接显示这个页面，可将仓库名创建为 `<你的用户名>.github.io`，这样访问：`https://<你的用户名>.github.io/`。

## 部署到 Vercel（免费、简单）
1. 访问 https://vercel.com 并登录（可用 GitHub 账号）。
2. 选择 “Add New…” → “Project”，点击 “Import” 你的 GitHub 仓库，或选择 “Deploy Other” → 直接上传本压缩包中的文件。
3. 几秒后会生成一个网址，形如：`https://<你的项目名>.vercel.app`。

## 部署到 Netlify（免费）
1. 访问 https://www.netlify.com 并登录。
2. 在 Dashboard 中点击 “Add new site” → “Deploy manually”。
3. 直接拖拽文件夹（或压缩包）进行部署，完成后会生成一个网址。

## 部署到 Gitee Pages（国内更快）
1. 在 Gitee 新建仓库并上传全部文件。
2. 前往仓库 “服务” → “Gitee Pages”，开启服务并选择要发布的分支。
3. 点击 “立即更新”，等待完成后即可获得访问链接。

---

### 修改你的信息
- 打开 `index.html`，直接搜索并替换：名字、头衔、邮箱、位置、亮点（含 MBTI）、链接等。
- 也可以把社交链接（GitHub / LinkedIn / X）改为你的真实地址。

### 自定义域名（可选）
- GitHub Pages / Vercel / Netlify 均支持绑定自定义域名（如 `yourname.com`）。
- 按平台提示在域名服务商处添加 CNAME 解析即可。

祝你使用愉快！
