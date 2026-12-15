# 初号机 · 起跑前一秒 | TOKYO-3

这是一个用 Three.js 制作的单文件 3D 网页习作。初号机定格在起跑前的一秒，镜头从全身切到手部和后脚，再从低角度拍摄上半身，最后停留在头部特写。你也可以随时拖动画面，自己选一个角度观察这个姿势。

## 本地体验

下载 [index.html](index.html)，用支持 WebGL 2 的浏览器打开并启用 JavaScript。页面内嵌了 Three.js、场景代码和样式，无需安装依赖或构建。

| 操作 | 效果 |
| --- | --- |
| 拖动画面 | 进入自由视角，旋转观察 |
| 滚动鼠标滚轮 | 拉近或拉远镜头 |
| 单击画面或按 `→` | 切到下一镜 |
| `←` | 切到上一镜 |
| 空格键 | 暂停或继续播放 |
| `Esc` | 从自由视角复位并保持暂停 |
| `H` | 跳到头部特写，在头部特写时按下则回到全身镜头 |

## 修改镜头

在 `index.html` 中搜索 `const shots`，可以找到五个镜头的配置。每个镜头的 `position` 决定相机位置，`target` 决定相机看向哪里，`duration` 以毫秒为单位控制时长。

例如，把手部镜头的 `duration` 从 `3000` 改为 `5000`，保存后刷新页面，就能看到这个镜头从 3 秒延长到 5 秒。

## 发布到 GitHub Pages

在仓库的 **Settings → Pages → Build and deployment** 中，将 **Source** 设为 **GitHub Actions**。

推送到 `main` 分支后，[部署工作流](.github/workflows/pages.yml) 会把 `index.html` 复制到 `_site/` 并发布。也可以在 **Actions → Deploy static site to GitHub Pages → Run workflow** 手动触发部署。

当前工作流只发布 `index.html`。如果以后把脚本、样式或模型拆成独立文件，记得在 `Prepare site` 步骤中将这些文件按原目录结构复制到 `_site/`。
