# CI provider 操作参考

先定位失败步骤。若原因依赖更早的安装、缓存或环境配置，再取该 job 的完整日志。重跑前核对授权覆盖的作业范围。GitHub Actions 还会重跑依赖所选 job 的后续作业，尤其要检查其中的部署和其他外部写入。

| provider | 读取日志 | 重跑范围 |
|---|---|---|
| GitHub Actions | `gh run view <run-id> --log-failed` 查看失败步骤，`gh run view --job <job-id> --log` 或网页查看指定 job 的完整日志 | 指定 job 用 `gh run rerun --job <job-id>`，选择所有失败 job 用 `gh run rerun <run-id> --failed`。仅需整次重跑且已获相应授权时使用 `gh run rerun <run-id>`。 |
| GitLab CI | job 完整日志（网页或 pipeline API） | 网页重试 job |
| Jenkins | Console Output 完整日志 | 网页重跑 build |

可用 `gh run view <run-id> --json jobs --jq '.jobs[] | {name, databaseId}'` 查找作为 `<job-id>` 的 `databaseId`。`gh` 不可用时采用网页或 API 等价操作。[日志选项](https://cli.github.com/manual/gh_run_view) · [重跑选项](https://cli.github.com/manual/gh_run_rerun)
