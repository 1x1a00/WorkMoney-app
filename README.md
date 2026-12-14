# 打工记账

个人用的打工收入 + 记账 App（PWA）。

## 上传到 GitHub Pages
1. GitHub 新建一个公开仓库，比如 `dagong`
2. 把这个文件夹里的所有文件上传到仓库根目录
3. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，保存
4. 等一两分钟，打开 `https://你的用户名.github.io/dagong/`

## 装到 iPhone
用 Safari 打开上面的网址 → 分享 → 添加到主屏幕。

## 以后更新
替换 index.html 后，把 sw.js 第一行的 `dagong-v1` 改成 `dagong-v2`（每次加 1），手机上 App 打开两次就会更新。
