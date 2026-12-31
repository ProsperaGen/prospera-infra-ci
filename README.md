<!-- Prospera SYSTEM HEADER (ADR-0032/SBOM) | 性質:doc(說明) | 設計:Kevin 架構(發明人) | 執行:AI 工具(Claude Code) | 驗證:tests/ | IP:創造性歸 Kevin(發明人), AI 為執行工具 -->
# prospera-infra-ci

ProsperaGen 各庫共用的自動檢查流程。各庫以 `@main` 呼叫，改這裡，各庫下次執行就生效。

## 使用

```yaml
jobs:
  ci:
    uses: ProsperaGen/prospera-infra-ci/.github/workflows/reusable-code-ci.yml@main
```

| 流程 | 用途 |
|---|---|
| `reusable-code-ci.yml` | 程式庫：測試、模型呼叫入口、密鑰掃描 |
| `reusable-governance.yml` | 治理庫與客戶庫：待辦編號格式、密鑰掃描 |
| `reusable-data-check.yml` | 資料庫：資料品質、密鑰掃描 |
| `reusable-pii-scan.yml` | 個資樣式掃描（執行 `scripts/pii_scan.py`） |
| `reusable-client-conformance.yml` | 客戶庫必備檔案（執行 `scripts/client_repo_conformance.py`，只報告） |

`scripts/governance_check.py` 由部分庫以主線網址直接下載執行，檔名與路徑不可更動。

## 測試

```
pip install -r requirements.txt
python -m pytest tests/ -q
python scripts/pii_scan.py --selftest
```

## 修改

從 `main` 開分支，名稱以 `new/` 開頭（例：`new/pytest-options`），再開申請單。本庫是公開庫：測試資料一律用虛構的公司、姓名與代號。
