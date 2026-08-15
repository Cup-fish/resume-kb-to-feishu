# QA 检查清单与脚本（qa-checks）

发布前必须逐项检查。**任何一项不通过禁止发布**，先在本地改完再写。

## 自查清单（先人工过一遍）

- [ ] 全文搜索 `→` `↓` `↑` `←` `─` `│` 等箭头/框线字符：出现在**代码块内**的必须改掉（注释里描述流程也不行），改为 Mermaid 或文字
- [ ] 所有流程/调用链/架构/状态转移都有对应 Mermaid 图，没有用代码块画 ASCII 示意图
- [ ] Mermaid 只用了支持类型：flowchart/graph、sequenceDiagram、stateDiagram-v2、erDiagram、classDiagram、mindmap、gantt（禁止 radar/journey/pie）
- [ ] Mermaid 节点 label 不含 `{}`（例外：菱形节点 `B{判断}` 语法、erDiagram 实体定义 `user {`、classDiagram 类体——这些是标准语法）
- [ ] 代码块只含真实代码（Java/SQL/Shell/TS/YAML/JSON），带中文注释
- [ ] 每篇 Mermaid 图 ≥ 4、表格 ≥ 4；全文合计 ≥ 15 张图
- [ ] 数字只来自简历原文；搜索 "QPS|延迟|万笔|99.9%|事故" 无编造指标；简历已有数字配了口径话术
- [ ] 文件大小：概念篇 8~15KB、题库篇 ≤15KB、项目篇 ≤30KB（超 40KB 拆篇）
- [ ] 文件名不含 Windows 禁用字符 `: * ? " < > |`

## PowerShell QA 脚本（Windows）

> ⚠️ Windows PowerShell 5.1 读无 BOM 的 UTF-8 脚本会乱码：**本脚本只用 ASCII 字符**（中文输出会乱码属正常，不影响检查结果）；路径用相对路径。

```powershell
# qa.ps1 —— 用法：在 workspace 根目录运行（docs 在 lark-work/<kb>/docs）
$docsDir = "lark-work\resume-kb\docs"   # 按实际路径改
$issues = New-Object System.Collections.ArrayList
foreach ($f in (Get-ChildItem $docsDir -Filter "*.md")) {
  $lines = Get-Content $f.FullName -Encoding UTF8
  $inCode = $false; $inMermaid = $false; $mermaidCount = 0; $tableCount = 0
  for ($i = 0; $i -lt $lines.Count; $i++) {
    $line = $lines[$i]
    if ($line -match '^```') {
      if ($line -match '^```mermaid') { $inMermaid = $true; $inCode = $false; $mermaidCount++ }
      elseif ($inMermaid) { $inMermaid = $false }
      else { $inCode = -not $inCode }
      continue
    }
    if ($inCode) {
      # 代码块内箭头/框线（Unicode 转义避免编码问题）：→ ↓ ↑ ← ─ │ ┌ ┐ └ ┘ ═ ║
      $bad = @('\u2192','\u2193','\u2191','\u2190','\u2500','\u2502','\u250c','\u2510','\u2514','\u2518','\u2550','\u2551')
      foreach ($c in $bad) {
        if ($line.Contains([char]::ConvertFromUtf32([Convert]::ToInt32($c.Substring(2),16)))) {
          [void]$issues.Add("$($f.Name):$($i+1) ARROW/BOX in code block: $($line.Trim())"); break
        }
      }
    }
    if (-not $inCode -and -not $inMermaid -and $line -match '^\s*\|.*\|\s*$') { $tableCount++ }
  }
  # mermaid 块整体检查
  $content = Get-Content $f.FullName -Raw -Encoding UTF8
  $mm = [regex]::Matches($content, '```mermaid(?s:.*?)```')
  foreach ($m in $mm) {
    if ($m.Value -match '(?m)^\s*(radar|journey|pie)\b') { [void]$issues.Add("$($f.Name) unsupported mermaid type") }
  }
  $kb = [math]::Round($f.Length / 1KB, 1)
  Write-Host ("{0} | {1} KB | mermaid={2} | tables={3}" -f $f.Name, $kb, $mermaidCount, $tableCount)
}
if ($issues.Count -eq 0) { Write-Host "QA PASS" } else { Write-Host "QA ISSUES:"; $issues | ForEach-Object { Write-Host $_ } }
```

## 数字真实性检查（人工）

```
搜索模式：QPS|延迟|万笔|租户|事故|99\.9%|并发数|亿级|日活
规则：
- 简历原文有的数字 → 保留 + 配口径话术
- 简历原文没有的 → 删除
```

## 发布前文件稳定性检查

子代理并行生成时可能仍在改文件：
```powershell
# 列出最近 5 分钟内有改动的文件——有输出则等代理完成或打断后再发布
Get-ChildItem "lark-work\resume-kb\docs" -Filter "*.md" | Where-Object { $_.LastWriteTime -gt (Get-Date).AddMinutes(-5) }
```
