<!-- Prospera SYSTEM HEADER (ADR-0032/SBOM) | 性質:doc(AI 作業說明) | 設計:Kevin 架構(發明人) | 執行:AI 工具(Claude Code) | 驗證:tests/ | IP:創造性歸 Kevin(發明人), AI 為執行工具 -->
# AGENTS.md — prospera-infra-ci

- 本庫是公開庫：不放客戶、個人或內部資料；測試資料用虛構內容。
- 改 `reusable-*.yml` 或 `scripts/` 會影響所有呼叫的庫，先跑 `python -m pytest tests/ -q`，合併後挑一個呼叫的庫實跑。
- `reusable-governance.yml` 與 `scripts/governance_check.py` 的名單常數要逐字一致，由 `tests/test_own_repo_blocking.py` 檢查。
- 分支名稱一律以 `new/` 開頭，其他名稱與標籤推不上來。
- 提交訊息、申請單與檔案內文一律繁體中文。
