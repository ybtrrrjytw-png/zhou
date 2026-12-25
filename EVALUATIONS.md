# 候選工具評估

更新：2026-12-25。準則：無具體用途唔裝；beta 保安工具唔上生產機；試裝喺隔離環境，試完匯報 keep/stop。

| 候選 | 類型 | 結論 | 理由 |
|---|---|---|---|
| DeskDive | 真實桌面控制 | 只評估 | repo 太新、Windows 未簽名、直控桌面截圖、API 可能收費 |
| NVIDIA/NOCA | 隔離目標機 | 觀望 | v0.0.1、需 Docker/隔離 Ubuntu、付費模型 key、功能重疊 |
| anthropics/sandbox-runtime (srt) | OS 程序限制 | 只評估 | beta research preview，保安邊界工具唔喺生產機試 |
| pydantic/monty | Python 子集沙箱 | 只評估 | 穩定版，但現有腳本要檔案/網絡，子集用唔上 |
| frontend-slides | 簡報技能 | 保留參考 | 部署要 Vercel 登入，預設停用，另行批准先開 |
| rea-video CLI | 視頻拆解 | 唔裝 | 用戶已決定唔裝，只留技能文件 |
| RTK / Headroom / Caveman / context-mode | 省 token | 唔裝，原理吸收 | 靠 Claude Code hook 或 API proxy，插唔入 Muse runtime；等效做法入 token-saver 技能 |
