# 备份备注（impeccable）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频来源：https://weixin.qq.com/sph/Am7P45IdFy（微信视频号「GitHub 近期最火的 10 个 skill」）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/pbakaus/impeccable |
| 备份仓库 | https://github.com/cenjinqing/jscode_impeccable |
| 关系 | fork，默认分支 main |
| 许可证 | Apache-2.0 |
| 星标 | 124,175（2026-12-09 查询） |
| 体积 | 953.7 MB |
| 语言 | Rust |
| 分支 / tag 页数 | 上游 8 / 2，备份 8 / 2（每页 100 条） |

## 用途

逐项打磨已有界面的细节

## 审计结论

此前已审：非后门。npm 无 postinstall，仅有 prepack（复制 README）；引擎二进制从 GitHub Releases 下载并做 sha256 校验；**含官方遥测**（安装/更新时询问、"Yes" 预选）。

## 风险与注意事项

遥测默认预选开启，关闭方式：`impeccable telemetry off` / `DO_NOT_TRACK=1` / `IMPECCABLE_NO_TELEMETRY=1`；账号上传（Design/Critiques/Screenshots/Prototypes/Setup）默认全关。953 MB 仓库仅抽审，未全量扫描。另有一份备份在 `jscode_beifen_design-skills` 合并仓。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/pbakaus/impeccable.git
git fetch upstream && git merge upstream/main
```
