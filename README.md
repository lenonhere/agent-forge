# agent-forge

Agent skills 仓库，供按需导入使用。

## 包含的 skills

- `prod-error-observability`：生产级错误处理、单一边界结构化日志、级别分层、脱敏、静态防回归与机器验收证据。
- `test-and-verification-discipline`：契约测试、断言治理、结构化 CLI 输出解析、词法扫描门禁、依赖边界与跨层协议核实。

## 安装

将下方 `<owner>` 替换为你的 GitHub 用户名或组织名：

列出全部 skill：

```bash
npx skills add <owner>/agent-forge --list
```

按需导入指定 skill：

```bash
npx skills add <owner>/agent-forge --skill prod-error-observability
npx skills add <owner>/agent-forge --skill test-and-verification-discipline
```

全部导入：

```bash
npx skills add <owner>/agent-forge --all
```
