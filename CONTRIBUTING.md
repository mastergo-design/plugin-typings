# 本地开发

```shell
npm install 
npm run commit
```

# 发布管理

发版已全部交给 CI，本地**不需要**执行任何脚本。

1. 打开 [Actions → Publish to NPM](https://github.com/mastergo-design/plugin-typings/actions/workflows/publish.yml)
2. 点击 `Run workflow`，选择分支为 `master`
3. 选择 `release-type`：
   - `patch` / `minor` / `major` → 发布正式版，打 `latest` 标签
   - `beta` → 发布预发布版，打 `beta` 标签；`version-increment` 控制递增几次（默认 0）
4. 点击运行。CI 会自动完成：构建 → 版本号递增 → 发布 npm → 提交 `chore: release vX.Y.Z` → 打 tag → 创建 GitHub Release

> 正式版和 beta 从同一个 `2.x.y` 主线上发。beta 会在正式版基础上 +1 并追加 `-beta.N`，
> 这样 beta 号不会越叠越长（例：`2.19.6` → beta 首次为 `2.19.7-beta.0`）。

手动兜底的发布入口见 `.github/workflows/manual-publish.yaml`（仅用于重发某个已存在的版本号）。
