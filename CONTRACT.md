<!-- Prospera SYSTEM HEADER (ADR-0032/SBOM) | 性質:doc(契約) | 設計:Kevin 架構(發明人) | 執行:AI 工具(Claude Code) | 驗證:tests/ | IP:創造性歸 Kevin(發明人), AI 為執行工具 -->
# CONTRACT｜prospera-infra-ci

## 定位
各庫共用的自動檢查流程。

## 提供
- `.github/workflows/reusable-*.yml`：五支可呼叫的流程
- `scripts/governance_check.py`、`scripts/pii_scan.py`、`scripts/client_repo_conformance.py`

## 界線
- 不執行業務邏輯，不需要任何金鑰。
- 流程檔名、參數名與腳本路徑是對外介面，改動前先確認呼叫的庫。
