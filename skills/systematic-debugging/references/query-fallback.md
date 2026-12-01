# 没有 Python 3.10+ 时查询项目记录

只在当前项目使用 `.aitasks/` 且没有可用 Python 3.10+ 时，在项目根目录执行。整个任务最多取三条关键词命中的标题，查多个文件时按剩余条数调整 `-m`。标题查询须先静默检查 Markdown 围栏，只有检查返回 1 才继续。发现围栏或读取失败时跳过该文件的标题和状态，标为未验证。关键词留在标题锚定式内。

```bash
if rg --no-config -q -- '^[[:blank:]]*(`{3,}|~{3,})' .aitasks/lessons.md; then
  printf '%s\n' '记录文件含围栏，标题和状态未验证。' >&2
elif [ "$?" -eq 1 ]; then
  rg --no-config -ni -m 3 -- '^##[[:blank:]]+.*(关键词一|关键词二)' .aitasks/lessons.md
fi
```

第一步有标题命中时，才逐条提取状态。标题在首行时没有前置元数据，直接标为未验证。将两个 `6` 换为标题行号减一，仅输出紧邻同类注释里的 `status`。

```bash
sed -nE -e '6s/^[ ]{0,3}<!-- aitasks:lesson( [^[:space:]<>]+)* status=(active|retired|superseded)( [^[:space:]<>]+)* -->[[:space:]]*$/status=\2/p' -e '6q' .aitasks/lessons.md
```

查 todo 时使用 `.aitasks/todo.md`、`aitasks:todo` 和状态 `active|completed|cancelled`。缺少对应状态或归属不明时标为未验证。两步结束即停止读记录文件。禁止宽泛关键词搜索、上下文行、区间读取或编写临时解析器。经验正文及适用性保留未验证，依据当前代码与契约取证。若无法隔离标题和状态输出，记为未验证，跳过经验查询。
