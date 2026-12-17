# 二套购房测算器

单文件、纯前端的购房测算页：输入总价、首付比例、利率、年限、面积与楼层，实时算出首付、月供（等额本息 / 等额本金）以及契税、维修资金等前期费用。

**在线地址**：https://wssliny.github.io/house-calculator/

## 说明

- 入口文件 `index.html`，CSS / JS 全部内联，没有构建步骤、没有依赖，双击就能用
- 默认参数：总价 75 万、首付 15%、年利率 3.5%、30 年、100 ㎡、13 层以上 → 月供约 2,863 元
- 口径：家庭二套；契税 ≤140㎡ 按 1%、>140㎡ 按 2%；维修资金按茂名分档（7 层及以下 37.5 元/㎡、8–12 层 42.5 元/㎡、13 层以上 45 元/㎡）
- 页面里所有金额均为估算，实际以银行审批、税务核定、公积金中心口径为准

## 本地预览

```powershell
Start-Process .\index.html
```

## 修改与发布

页面是 GitHub Pages 分支部署：`Settings → Pages → Source: Deploy from a branch → main / (root)`。

改完文件提交、推送，1 分钟左右自动重新发布：

```powershell
git add -A
git commit -m "update calculator"
git push
```

也可以直接在仓库页按 `.` 键进 github.dev 网页版编辑器改 `index.html`，提交后同样会自动发布。

## 目录

```
index.html   页面本体（唯一产物）
README.md    本文件
```