# 更新记录


## 0.5.15 (2026-12-29)

- 补齐插件目录展示资产：`assets/icon.png`、`screenshots.json`、`screenshots/01-dsh-toolbox.png`，并提供版本名与稳定名发布 tarball 供 dsh-market 更新检查。
- README 增补目录权限扫描说明。

## 0.5.14 (2026-12-17)

- 按 dshopen.org 收录审核建议，公网出口查询的备用地址由明文 `http://ip-api.com` 改为 HTTPS 的 `https://ipwho.is/`；主用 `https://myip.ipip.net` 不变，失败仍返回 null 不影响其它字段。

## 0.5.13 (2026-12-17)

- 仓库迁移到新 GitHub：`https://github.com/Haoming0311/dsh-toolbox`；README 中的徽章、安装地址同步更新。
- 合并本地 12-10 工作区代码：客户端卡顿/冻结探针（上报到宿主 `/api/toolbox/net/freeze`，写入 `~/.dsh/toolbox-freeze.jsonl`）、网络日志与页面体量采样；排查长任务、心跳空档和越用越卡的情况时能留下数据。
- 补齐 `cordis.patch.yml` 与 `LICENSE` 到发布包与仓库。

## 0.5.5 (2026-11-24)

- README.md 改为中英双语：英文整段并入默认 README（npm 页面、GitHub 首页、插件目录都能直接读到英文），README.en.md 保留为独立单语文件。

## 0.5.4 (2026-11-24)

- README 增加「你可能正卡在这几件事上 / 装上之后」两节（中英文）。

## 0.5.3 (2026-11-24)

- 新增英文 README（README.en.md），随包一起发布。

## 0.5.2 (2026-11-24)

修复：

- jsonGet 没有超时，上游卡住时请求一直挂着；现在 15 秒超时。
- 下载流不可中断；改为 AbortSignal.any([中断, 120s])。
- install.ps1 增加包名规范化，并重新同步安装副本。

更早版本的记录见仓库 git 历史。
