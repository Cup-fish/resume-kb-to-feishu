# 飞书发布流程（publish-workflow）

> 使用新版 CLI 语法（v1.0.86 实测）。**旧语法 `--markdown @file --mode overwrite` 已移除**，必须用 `--command overwrite --content @file --doc-format markdown`。
> 身份统一 `--as user`（知识空间/文档是用户个人资源）。Windows 下命令用 PowerShell 执行。

## 步骤 0：前置检查

```bash
lark-cli auth status --json --verify
# 期望：user identity verified: true；scope 含 wiki:space:write_only / wiki:node:create / docx:document:write_only
```

失败处理见 SKILL.md「常见问题 Q1」（清理 `~/.lark-cli/locks/` 陈旧锁文件；AI 沙箱下需提升权限）。

## 步骤 1：创建独立工作目录（强制执行）

```bash
# Windows PowerShell
$workDir = "lark-work\$(Get-Date -Format yyyyMMdd_HHmmss)_resume_kb"
New-Item -ItemType Directory -Force -Path "$workDir\docs" | Out-Null
# 后续所有文件（SPEC.md、docs/NN-*.md、nodes.json）都放这里
```

## 步骤 2：创建知识空间（或解析目标父节点）

```bash
# A. 新建知识空间（仅 user 身份）
lark-cli wiki +space-create --name "<姓名>面试复习知识库" --description "<一句话说明>" --as user
# 返回 data.space_id —— 记录

# B. 或解析已有父节点 URL（https://xxx.feishu.cn/wiki/<node_token>）
lark-cli wiki +node-get --node-token "<wiki_url>" --as user
# 返回 data.space_id / data.node_token —— 记录
```

## 步骤 3：创建目录节点 + 文档节点

```bash
# 目录节点（第一部分/第二部分/第三部分）：
lark-cli wiki +node-create --space-id <space_id> --title "第一部分 · 技能知识点复习" --obj-type docx --as user
# 文档节点（放在对应目录节点下）：
lark-cli wiki +node-create --space-id <space_id> --parent-node-token <目录node_token> --title "01-<标题>" --obj-type docx --as user
# 根节点文档（00 导览）不带 --parent-node-token
```

每次返回 `data.node_token`（用于链接/改名）与 `data.obj_token`（用于写入）。**建议批量创建并把 {title, node_token, obj_token} 存到 nodes.json**，供发布脚本循环使用：

```powershell
$nodes = @()
foreach ($t in @("01-...","02-...")) {
  $raw = lark-cli wiki +node-create --space-id $spaceId --parent-node-token $parent --title $t --obj-type docx --as user --format json 2>$null
  $o = ($raw -join "`n") | ConvertFrom-Json
  $nodes += [PSCustomObject]@{ title=$t; node_token=$o.data.node_token; obj_token=$o.data.obj_token }
}
$nodes | ConvertTo-Json -Depth 3 | Set-Content "nodes.json" -Encoding UTF8
```

## 步骤 4：逐篇写入文档

```bash
# @file 只接受相对路径：先切到 docs 目录
cd <workDir>/docs
lark-cli docs +update --doc <obj_token> --command overwrite --content "@NN-xxx.md" --doc-format markdown --as user --format json
# 成功标志：ok: true（不要看 code==0，错误信封才是 {code,msg} 格式）
```

批量发布脚本（PowerShell 骨架）：

```powershell
$nodes = Get-Content "nodes.json" -Raw -Encoding UTF8 | ConvertFrom-Json
foreach ($n in $nodes) {
    $prefix = $n.title.Substring(0,2)
    $file = Get-ChildItem "docs" -Filter "$prefix-*.md" | Select-Object -First 1
    Push-Location "docs"
    $raw = lark-cli docs +update --doc $n.obj_token --command overwrite --content "@$($file.Name)" --doc-format markdown --as user --format json 2>$null
    $o = ($raw -join "`n") | ConvertFrom-Json
    if ($o.ok) { Write-Host "WRITTEN: $($n.title)" } else { Write-Host "FAIL: $($o.error.message)" }
    Pop-Location
    Start-Sleep -Seconds 2
}
```

## 步骤 5：验证写入成功

```bash
# 写入是异步的：等待 8~12 秒
Start-Sleep -Seconds 12
lark-cli api GET "/open-apis/docx/v1/documents/<obj_token>" --as user
# 成功标志：data.document.revision_id > 1
```

可选抽查渲染质量：
```bash
lark-cli docs +fetch --doc <obj_token> --scope full --as user
# Mermaid 已渲染的标志：XML 中出现 <whiteboard ... type="mermaid">
```

## 步骤 6：统一修正节点标题

`docs +update --command overwrite` 会用 markdown H1 覆盖节点标题（如变成 "Doc 01-xxx"）。发布完成后逐篇改回规范标题（改标题不改变 node_token）：

```bash
lark-cli drive +update-title --url "https://<tenant>.feishu.cn/wiki/<node_token>" --title "01-<规范标题>" --as user
```

## 步骤 7：生成链接清单

```bash
# 文档链接格式：https://<tenant>.feishu.cn/wiki/<node_token>
# 知识空间链接：https://<tenant>.feishu.cn/wiki/<space根节点token>
# 用 wiki +node-list --space-id <space_id> 拉全量节点，输出 title + url 表格交付用户
```

## 关键注意事项

| 坑 | 处理 |
|---|---|
| 写入后 revision 仍为 1 | 异步未完成，等 8~12s 重查 |
| 标题被 H1 覆盖 | 步骤 6 强制改回 |
| `@file` 绝对路径报 unsafe file path | 先 cd / Push-Location 到文件所在目录 |
| 中文文件名 + PowerShell | 用 UTF-8 编码的 .ps1 脚本（或逐条命令执行） |
| 大规模批量创建节点 | 先存 nodes.json 再循环，避免丢失 token 映射 |
| 发布后子代理又改文件 | 发布前检查文件 mtime 稳定性（见 qa-checks.md） |
