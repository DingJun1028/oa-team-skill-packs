# OA-Team 30 萬能蜂群 — 技能打包清單

> 生成日期：2026-08-08
> 來源：`C:\Users\dingj\AppData\Local\hermes\skills\`
> 完整性：兩包均經 `zipfile.testzip()` 驗證無損

## 打包檔案

| 檔名 | 大小 | 檔數 | 內容 | 還原路徑 |
| --- | --- | --- | --- | --- |
| `oa-team-soul-canon.zip` | 22,395 B | 8 | 靈魂核心聖典單包（自含全文 SKILL.md + references/scripts/templates） | 解壓到 `hermes/skills/autonomous-ai-agents/` |
| `oa-team-all-skills-2026-08-08.zip` | 99,577 B | 34 | 含下列 5 個技能之合包 | 解壓到 `hermes/skills/`（路徑自對齊） |

## 含括技能（5 個）

1. **oa-team-soul-canon** — 靈魂核心聖典：5T 協定、30 矩陣、協作缺口補齊、AI Station 生產線、電子報、進化路線圖、增量整合模式。設計與對齊層。
2. **oa-team-swarm-ultra** — ESG-GO 終極最佳實踐版 30 蜂群。
3. **oa-team-crewai-swarm** — CrewAI 30 蜂群 JSON-first 建構。
4. **oa-team-swarm** — 通用 30-agent 監控蜂群（環境/收集/分析/報告/協調）。
5. **esggo-oa-team-swarm** — esggo VPS 部署實戰（SSH 解鎖、agents-cli 幻影命令、cron 投遞、OmniGateway 架構）。

## 層級關係

- `oa-team-soul-canon` = 靈魂契約來源（設計/對齊）
- `oa-team-swarm` / `esggo-oa-team-swarm` = 運維/部署實戰
- `oa-team-swarm-ultra` / `oa-team-crewai-swarm` = 執行型蜂群建構

## 還原步驟

```bash
# 單包
unzip oa-team-soul-canon.zip -d ~/AppData/Local/hermes/skills/autonomous-ai-agents/

# 合包（整包丟回 skills/ 自動對齊分類目錄）
unzip oa-team-all-skills-2026-08-08.zip -d ~/AppData/Local/hermes/skills/
```

## 備註

- 系統無 `zip`/`7z` CLI，打包以 Python `zipfile` 執行。
- 命名規範參見 `esggo-oa-team-swarm/references/oa-framework-meta.md` 與 `oa-naming-standards` 技能。
