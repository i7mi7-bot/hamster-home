# i7mi7 · 小小仓鼠之家

这是已经构建好的独立网站，可以直接上传 GitHub Pages。无需在 GitHub 上安装依赖或执行构建。

## 上传步骤

1. 解压 `i7mi7-habitat-github-pages.zip`。
2. 在 GitHub 创建一个 Public 仓库，建议名称 `i7mi7-habitat`。
3. 仓库首页选择 **Add file → Upload files**，把解压后的全部文件和文件夹拖入上传区域，点击 **Commit changes**。要让 `index.html` 直接位于仓库根目录；不要上传 ZIP 本身，也不要再套一层外部文件夹。
4. 进入 **Settings → Pages**，Source 选择 **Deploy from a branch**，Branch 选择 **main**，文件夹选择 **/(root)**，点击 **Save**。
5. 等待发布完成，Pages 页面会显示实际网址。若使用仓库名 `i7mi7-habitat`，网址通常为 `https://你的用户名.github.io/i7mi7-habitat/`。

GitHub 官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 上传后的目录

```text
index.html
favicon.svg
.nojekyll
README.md
assets/
fonts/
models/
vision/
```

所有文件夹都要上传。`vision` 中的 WASM 和手部模型是摄像头识别功能所需的资源；`models` 中是作品集复用的五个 3D 模型。

如果上传至原作品集仓库，请把整个网站放进新建的 `habitat/` 子文件夹，再从原作品集链接到 `./habitat/`。不要用这里的 `index.html` 覆盖原作品集首页。

## 使用

- 用鼠标缓慢滑过仓鼠进行抚摸，快速划过可触发弹跳。
- 按住便便拖入绿色垃圾桶后松开，或点击「打扫」。
- 点击播放试听曲，或使用「放一首我的歌」选择本地音乐。
- 点击「开启摄像头互动」并允许相机权限；摄像头画面和本地歌曲在浏览器本地处理。
- 摄像头须在 HTTPS（GitHub Pages 地址）或 localhost 下使用，不要直接双击 index.html 测试。

发布包生成日期：2026-12-02。
