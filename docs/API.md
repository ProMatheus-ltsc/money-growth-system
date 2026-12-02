# money-growth-system 接口文档

> 本文档由源码自动提取生成（`scripts/gen_api_docs.py`），与代码同步维护。
> 数据落库：Cloudflare D1 `fam-asset-db`。

## 路由总览

| 模块 | 端点数 |
|---|---|
| `/api` | 49 |
| **合计** | **49** |

## `/api`

| 方法 | 路径 | 需登录 | 入参 | 主要响应字段 |
|---|---|---|---|---|
| `GET` | `/api/ai/analyses` | — | — | — |
| `POST` | `/api/ai/analyses` | — | — | — |
| `DELETE` | `/api/ai/analyses/:id` | — | — | — |
| `GET` | `/api/ai/export` | — | — | — |
| `POST` | `/api/auth/create-viewer` | — | — | — |
| `POST` | `/api/auth/init` | — | — | — |
| `POST` | `/api/auth/login` | — | — | — |
| `POST` | `/api/auth/logout` | — | — | — |
| `GET` | `/api/auth/maintenance` | — | — | — |
| `POST` | `/api/auth/maintenance` | — | — | — |
| `GET` | `/api/auth/me` | — | — | — |
| `GET` | `/api/auth/users` | — | — | — |
| `DELETE` | `/api/auth/users/:id` | — | — | — |
| `POST` | `/api/auth/verify-invite` | — | — | — |
| `GET` | `/api/backups/export` | — | — | — |
| `POST` | `/api/backups/import` | — | — | — |
| `GET` | `/api/cat-configs` | — | — | — |
| `POST` | `/api/cat-configs` | — | — | — |
| `GET` | `/api/contingent-liabilities` | — | — | — |
| `POST` | `/api/contingent-liabilities` | — | — | — |
| `DELETE` | `/api/contingent-liabilities/:id` | — | — | — |
| `PUT` | `/api/contingent-liabilities/:id` | — | — | — |
| `GET` | `/api/debts` | — | — | — |
| `POST` | `/api/debts` | — | — | — |
| `DELETE` | `/api/debts/:id` | — | — | — |
| `PUT` | `/api/debts/:id` | — | — | — |
| `GET` | `/api/depreciation` | — | — | — |
| `POST` | `/api/depreciation` | — | — | — |
| `DELETE` | `/api/depreciation/:id` | — | — | — |
| `GET` | `/api/health` | — | — | — |
| `GET` | `/api/health/config` | — | — | — |
| `PUT` | `/api/health/config` | — | — | — |
| `GET` | `/api/pdf/payload` | — | — | — |
| `GET` | `/api/report-snapshots` | — | — | — |
| `POST` | `/api/report-snapshots` | — | — | — |
| `GET` | `/api/report-snapshots/:id` | — | — | — |
| `GET` | `/api/report-snapshots/compare` | — | — | — |
| `GET` | `/api/reports/assets` | — | — | — |
| `GET` | `/api/reports/finance` | — | — | — |
| `GET` | `/api/revaluation` | — | — | — |
| `POST` | `/api/revaluation` | — | — | — |
| `DELETE` | `/api/revaluation/:id` | — | — | — |
| `GET` | `/api/revaluation/:id` | — | — | — |
| `GET` | `/api/snapshots` | — | — | — |
| `GET` | `/api/snapshots/:month` | — | — | — |
| `PUT` | `/api/snapshots/:month` | — | — | — |
| `POST` | `/api/snapshots/:month/correct` | — | — | — |
| `GET` | `/api/tree` | — | — | — |
| `POST` | `/api/tree` | — | — | — |

## 通用约定

- 响应统一信封：`{ success: boolean, data: T | null, error: { code, message } | null }`。
- 认证方式：HttpOnly Cookie 会话（登录后由服务端下发），受保护接口未通过校验返回 401。
- 写接口需带 `Origin` 同源或 `Sec-Fetch-Site` 非 cross-site，否则 403。
- 幂等：带 `idempotencyKey` 的写接口重复提交返回首次结果。
