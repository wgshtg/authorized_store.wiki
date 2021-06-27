## Branch

### Naming Convention
`{type}/{name}`, `name` should be use hyphens as separators.  

Types:
- feature: 新增/修改功能
- bugfix: 修復 bug (開發分支)
- hotfix: 修復 bug (發布分支)

## Commit

### Subject Naming Convention
`{type}:{title}`

Types:  
- feat: 新增/修改功能 (feature)。
- fix: 修補 bug (bug fix)。
- docs: 文件 (documentation)。
- style: 格式 (不影響程式碼運行的變動 white-space, formatting, missing semi colons, etc)。
- refactor: 重構 (既不是新增功能，也不是修補 bug 的程式碼變動)。
- perf: 改善效能 (A code change that improves performance)。
- test: 增加測試 (when adding missing tests)。
- chore: 建構程序或輔助工具的變動 (maintain)。

## Tag
### Use SemVer 
`v{major}.{minor}.{patch}`

參考連結:
- https://wadehuanglearning.blogspot.com/2019/05/commit-commit-commit-why-what-commit.html
- https://gist.github.com/digitaljhelms/4287848
- https://semver.org/lang/zh-TW/
