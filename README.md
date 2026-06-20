# 世界杯预测器网站发布说明

这个目录是可以直接发布的静态网站：

- `index.html`
- `predictor_data.js`

## GitHub Pages 发布

1. 新建 GitHub 仓库，例如 `worldcup-predictor-site`。
2. 上传本目录里的两个文件到仓库根目录。
3. 进入仓库 `Settings -> Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main` 和 `/root`。
6. 保存后等待 1-3 分钟。

网址通常是：

`https://你的用户名.github.io/worldcup-predictor-site/`

## 每天更新数据

先运行插件脚本更新数据，然后把新的 `predictor_data.js` 上传覆盖即可。
