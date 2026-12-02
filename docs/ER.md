# money-growth-system 数据库 ER 图

> 由 `migrations/*.sql` 自动提取生成，共 23 张业务表。

```mermaid
erDiagram
  ai_analyses {
    INTEGER id
    TEXT analysis_date
    TEXT asset_month
    TEXT payload_json
    TEXT created_at
  }
  asset_depreciation {
    INTEGER id
    INTEGER node_id
    INTEGER config_id
    TEXT depreciation_category
    REAL original_value
    TEXT purchase_date
    INTEGER useful_life_months
    REAL salvage_rate
    TEXT salvage_mode
    REAL market_salvage_value
    TEXT created_at
  }
  asset_revaluations {
    INTEGER id
    INTEGER node_id
    TEXT revaluation_date
    INTEGER previous_value_cents
    INTEGER new_value_cents
    INTEGER change_cents
    TEXT change_type
    TEXT reason
    TEXT appraiser
    INTEGER created_by
    TEXT created_at
  }
  cat_configs {
    INTEGER id
    INTEGER version
    INTEGER threshold_cents
    TEXT created_at
  }
  cat_items {
    INTEGER id
    INTEGER config_id
    INTEGER parent_id
    TEXT direction
    TEXT name
    INTEGER sort_order
    TEXT created_at
  }
  contingent_liabilities {
    INTEGER id
    TEXT name
    TEXT liability_type
    INTEGER estimated_amount_cents
    TEXT probability
    TEXT counterparty
    TEXT start_date
    TEXT expiry_date
    TEXT description
    TEXT status
    INTEGER created_by
    TEXT created_at
    TEXT updated_at
  }
  correction_logs {
    INTEGER id
    INTEGER snapshot_id
    TEXT corrected_at
    TEXT diff_json
    INTEGER operator_id
    TEXT operator_name
  }
  debts {
    INTEGER id
    TEXT name
    TEXT debt_type
    TEXT term
    INTEGER balance_cents
    REAL annual_rate
    INTEGER monthly_payment_cents
    INTEGER fixed_repayment
    INTEGER enabled
    INTEGER sort_order
    TEXT created_at
    TEXT updated_at
  }
  gate_tokens {
    TEXT token
    TEXT expires_at
    TEXT created_at
  }
  health_config {
    TEXT key
    TEXT value
    TEXT updated_at
  }
  ip_rate_limit {
    TEXT ip
    INTEGER failed_attempts
    TEXT locked_until
    TEXT last_attempt_at
  }
  login_audit_log {
    INTEGER id
    TEXT ip
    TEXT username
    INTEGER success
    TEXT reason
    TEXT created_at
  }
  monthly_snapshots {
    INTEGER id
    TEXT month
    INTEGER tree_config_id
    INTEGER cat_config_id
    INTEGER total_assets_cents
    INTEGER total_debt_cents
    INTEGER total_income_cents
    INTEGER total_expense_cents
    TEXT created_at
    TEXT updated_at
    TEXT corrected_at
  }
  report_snapshots {
    INTEGER id
    TEXT report_type
    TEXT start_month
    TEXT end_month
    TEXT generated_at
    INTEGER total_assets_cents
    INTEGER net_worth_cents
    REAL debt_ratio
    INTEGER period_balance_cents
    TEXT payload_json
  }
  sessions {
    TEXT token
    INTEGER user_id
    TEXT expires_at
    TEXT created_at
  }
  snapshot_assets {
    INTEGER id
    INTEGER snapshot_id
    INTEGER node_id
    INTEGER balance_cents
    INTEGER has_new_funds
    TEXT update_source
  }
  snapshot_cat_amounts {
    INTEGER id
    INTEGER snapshot_id
    INTEGER cat_item_id
    INTEGER amount_cents
  }
  snapshot_debts {
    INTEGER id
    INTEGER snapshot_id
    INTEGER debt_id
    INTEGER balance_cents
    INTEGER repayment_cents
  }
  snapshot_gains {
    INTEGER id
    INTEGER snapshot_id
    INTEGER module_node_id
    INTEGER gain_cents
  }
  snapshot_large_items {
    INTEGER id
    INTEGER snapshot_id
    TEXT direction
    INTEGER cat_item_id
    TEXT name
    INTEGER amount_cents
    TEXT created_at
  }
  tree_configs {
    INTEGER id
    INTEGER version
    TEXT effective_from_month
    TEXT note
    TEXT created_at
  }
  tree_nodes {
    INTEGER id
    INTEGER config_id
    INTEGER parent_id
    TEXT name
    TEXT node_type
    REAL target_rate_annual
    TEXT update_freq
    INTEGER enabled
    INTEGER sort_order
    TEXT identity_info
    INTEGER is_placeholder
    TEXT created_at
    TEXT asset_category
    TEXT liquidity
  }
  users {
    INTEGER id
    TEXT username
    TEXT password_hash
    TEXT salt
    TEXT role
    INTEGER failed_attempts
    TEXT locked_until
    TEXT created_at
  }
```

## 表清单

| 表 | 字段数 | 来源迁移 |
|---|---|---|
| `ai_analyses` | 5 | 0001_init.sql |
| `asset_depreciation` | 11 | 0004_depreciation.sql |
| `asset_revaluations` | 11 | 0007_health_audit.sql |
| `cat_configs` | 4 | 0001_init.sql |
| `cat_items` | 7 | 0001_init.sql |
| `contingent_liabilities` | 13 | 0007_health_audit.sql |
| `correction_logs` | 6 | 0001_init.sql |
| `debts` | 12 | 0001_init.sql |
| `gate_tokens` | 3 | 0006_gate_tokens.sql |
| `health_config` | 3 | 0007_health_audit.sql |
| `ip_rate_limit` | 4 | 0005_login_audit.sql |
| `login_audit_log` | 6 | 0005_login_audit.sql |
| `monthly_snapshots` | 11 | 0001_init.sql |
| `report_snapshots` | 10 | 0001_init.sql |
| `sessions` | 4 | 0001_init.sql |
| `snapshot_assets` | 6 | 0001_init.sql |
| `snapshot_cat_amounts` | 4 | 0001_init.sql |
| `snapshot_debts` | 5 | 0001_init.sql |
| `snapshot_gains` | 4 | 0001_init.sql |
| `snapshot_large_items` | 7 | 0001_init.sql |
| `tree_configs` | 5 | 0001_init.sql |
| `tree_nodes` | 14 | 0001_init.sql |
| `users` | 8 | 0001_init.sql |
