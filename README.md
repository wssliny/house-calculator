# 二套购房测算器（静态页）

一个单文件、纯前端的购房测算页面：输入总价、首付比例、利率、年限、面积与楼层，实时输出首付、月供（等额本息 / 等额本金）与契税、维修资金等前期费用。

- 入口文件：`index.html`（CSS / JS 全部内联，无构建、无依赖）
- 默认参数：总价 75 万、首付 15%、年利率 3.5%、30 年、100 ㎡、13 层以上
- 适用口径：家庭二套，契税 ≤140㎡ 按 1%、>140㎡ 按 2%；维修资金按茂名分档（37.5 / 42.5 / 45 元/㎡）

## 本地预览

直接双击 `index.html`，或：

```powershell
Start-Process .\index.html
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（Public），不要勾选初始化 README。
2. 本地已初始化并提交，推送即可：

```powershell
git remote add origin https://github.com/<用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

3. 仓库 Settings → Pages → Build and deployment
   - Source: `Deploy from a branch`
   - Branch: `main` / 目录 `/(root)`
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

如果改用 GitHub Actions 部署（仓库里有 `.github/workflows/pages.yml`），把 Source 改成 `GitHub Actions`，
之后每次 `git push` 会自动发布，页面地址同上。

## 在线编辑

- 仓库页按 `.` 键 → 进入 github.dev 网页版编辑器，可直接改 `index.html` 并提交
- 需要能运行调试：Code → Codespaces → Create codespace on main

## 免责

页面内所有金额均为估算，实际以银行审批、税务核定和公积金中心口径为准。