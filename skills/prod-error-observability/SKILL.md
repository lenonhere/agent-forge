---
name: prod-error-observability
description: Enforce single-boundary error handling, structured logging, redaction, and machine-verified acceptance. Use when editing HTTP/RPC error paths, auth/CSRF/rate-limit rejections, external dependency calls, async jobs, logging/tracing pipelines, or frontend 401/403 interceptors.
---

# 生产级错误处理与日志可观测性规范

## 适用范围
HTTP/RPC 常驻服务、后端接口、鉴权与安全拦截、外部依赖调用、后台异步任务、日志与 Tracing 管线，以及前端 `401`/`403` 全局拦截器。

## 1. 对内记录与对外展示解耦
- **全部后端错误必须留日志**：HTTP 4xx/5xx、鉴权与安全拦截（登录失败、CSRF、权限拒绝、限流）、外部依赖故障（DB/缓存/对象存储/第三方 API）、后台协程与异步任务失败。
- **保留原始错误与细粒度原因**：错误出口函数与中间件接收原始 `error` 及内部排查用 `error_reason`（如区分 `user_not_found` 与 `invalid_password`、`missing_header` 与 `origin_denied`）；对外防枚举或脱敏只在响应层处理，不要丢弃底层 `error` 只传硬编码文案。
- **对外响应独立脱敏**：HTTP 响应只返回脱敏后的错误码、安全提示与 `trace_id`/`request_id`；SQL、内网地址、文件路径与调用栈只留内部日志。
- **前端区分 `401`/`403` 场景**：全局拦截器区分“登录/鉴权接口自身失败”与“已登录态会话失效”；登录凭据错误保留原始鉴权失败语义，不要覆盖成“会话已过期”。

## 2. 单一边界收口、级别分层与字段契约
- **单一边界收口**：HTTP 请求错误挂载到请求上下文，由请求边界日志中间件在请求结束时恰好输出 1 条结构化记录；异步任务与后台协程在顶层边界收口，避免跨层重复打印或漏打。
- **`ERROR`**：5xx、数据库/缓存/存储/上游依赖故障、非预期解码或状态错误、后台任务失败。记录脱敏后的完整错误链；已接入 Tracing 时，同步给当前 Span 标记 `Error` 并记录异常事件。
- **`WARN`**：4xx 参数校验、鉴权/权限/CSRF/限流拒绝、可预期降级。只记录低基数 `error_code` 与细粒度 `error_reason`，不要打印堆栈，避免污染 5xx 告警。
- **客户端主动断连**：如 `context.Canceled`、`EPIPE`、`ECONNRESET`，单独归类记录，不要按服务端故障打 `ERROR`。
- **字段类型全局一致**：全项目同名日志字段保持单一 JSON 类型（如 `error` 始终为字符串，`error_code` 与 `error_reason` 始终为低基数字符串），防止日志采集器与检索系统（如 Fluent Bit / OpenObserve / ES）建索引冲突。

## 3. 脱敏管线与错误上下文
- 所有错误日志经过项目既有的脱敏/截断管道；敏感字段（明文密码、Cookie、Session、Authorization/Bearer Token、API Key、私钥、原始 Base64 大载荷）在进入日志前清除或掩码。
- 除明确无害的资源关闭外，所有失败向上返回或记录带上下文（`trace_id`/`job_id`/关键业务 ID）的 `WARN`/`ERROR` 日志；不要无理由忽略错误返回值（如 Go `_ = fn()`、Python `except: pass`、JS/TS 空 `catch {}`）。

## 4. 设计排查与机械化防回归
- **设计前先查一手源码**：改造或排查错误日志时，直接盘点全仓实际错误出口、中间件、静默丢错点与日志采集配置（如解析器规则），依据源码实施。
- **优先静态门禁防回归**：通过 AST 检查、linter（如 `errcheck`/`errorlint`）或单测守卫，拦截“绕过标准错误出口的裸响应”、“5xx 分支丢弃原始 `error`”、“未说明的静默丢错”。

## 完成标准（机器验证）
涉及新增或修改错误出口、鉴权、日志链路或上线前验收时，以下 4 项全部核验通过：
1. **日志捕获断言**：用内存 buffer/mock sink 抓取真实日志 JSON，每笔错误恰好 1 条、字段完整、类型一致。
2. **无上下文盲排障**：仅凭单条错误日志（不看响应体、不查库）即可分辨具体失败根因。
3. **敏感信息哨兵测试**：请求中注入哨兵密码/Token/API Key/Base64，对外响应无内部细节且日志全文不含明文敏感串。
4. **链路一致性**：启用 Tracing 时，用内存 Exporter 验证 5xx Span 已标为 `Error` 且 `trace_id` 与日志一一对应。
