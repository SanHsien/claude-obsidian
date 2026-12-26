# 維護決策

## 2026-08-28：建立 Windows-first 維護型 fork

**決定**：fork `AgriciDaniel/claude-obsidian`，保留 MIT 與完整歷史，預設分支維持 `main` 以降低與上游同步摩擦。本線聚焦 Windows 開發 gate、fork CI，以及逐筆審查的上游追蹤。根目錄 `README.md` 保持上游英文產品說明。

**理由**：上游已是可安裝的 Claude Code 外掛（15 個 Agent Skills + 標準庫 Python 核心），符合維護者用本機 Markdown 當第二大腦的需求。產品 CI 會驗證 README 的 `--apply` 範例與套件契約，把落地頁改成繁中會炸掉產品驗證——這是 everything-claude-code 已經踩過的坑。授權是 MIT，fork 修改同樣走 MIT。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者與 MIT 標示。
- `skills/*/SKILL.md`、`claude_obsidian/` 保持產品規格，不用維護索引覆寫。
- 不把產品 skill 翻譯成繁體；產品語言跟隨上游。
- 上游更新必須逐筆審查。
- 不回貢，除非維護者在當次對話明確同意。

## 2026-08-28：維護線直接推 main

**決定**：fork 維護不再開功能分支。改完在本機跑 gate，通過後直接推 `origin/main`。遠端只留 `main`；`upstream/main` 只追蹤。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。

**限制**：

- Dependabot 與外部 fork 仍可能開 PR，讀 diff 後再合併，不自動合併。
- 不推 `upstream`，不 force-push `main`。
- 不刪 `upstream` remote。

## 2026-08-28：不改寫產品 README／不另做 README.en.md

**決定**：根目錄 `README.md` 只加頂部 overlay，正文保持上游英文。不新增 `README.en.md`。繁中維護寫在 `FORK.md`、`docs/fork/`、`REVIEW.md`。

**理由**：`claude_obsidian/package_validation.py` 會掃 `README.md`、`docs/*.md`、`skills/**/*.md` 的 `--apply` 範例。產品 `test.yml` 是 hermetic 回歸。everything-claude-code 把落地頁改繁中曾讓產品 CI 失敗。

**限制**：`docs/fork/` 不放進 `docs/*.md` 的產品驗證 glob（該 glob 非遞迴）。`docs` 仍在 release `include_roots`，但 `docs/fork/**` 已用 `exclude_globs` 擋掉。`tools/` 不在 `include_roots`。

## 2026-08-28：保留產品 test.yml，不加官方-repo-only guard

**決定**：`.github/workflows/test.yml` 在本 fork 繼續跑 Linux／macOS 全測與 Windows portable smoke。

**理由**：這是產品回歸，不是會發佈或覆寫 README 的 workflow。閘住它等於本線不再驗證產品。

**限制**：上游若新增會自動 tag／publish／開 issue 的 workflow，merge 時要加官方 repo 閘門。

## 2026-08-28：不改 plugin.json 與 FUNDING.yml

**決定**：`.claude-plugin/plugin.json` 的 homepage／repository 仍指向上游。`.github/FUNDING.yml` 仍是上游 Skool 連結。

**理由**：改掛 `SanHsien/claude-obsidian` 會把 fork 包裝成第二個官方 marketplace。不把贊助改掛到維護者。

**限制**：本線 README overlay 與 `FORK.md` 不轉載 Skool CTA。

## 2026-08-28：不改產品 .gitattributes

**決定**：維持上游 `* -text`。不套其他 fork 的 `* text=auto eol=lf`。

**理由**：frontmatter 解析要求精確 `---\n`，templates、release manifests、approval plans 必須跨平台 byte-identical。Windows CI 在 checkout 前關掉 `core.autocrlf`。

## 2026-08-28：不新增根目錄 CLAUDE.md

**決定**：本 fork 不新增 `CLAUDE.md`。Claude Code 入口走開頭已加 overlay 的 `AGENTS.md`。

**理由**：產品 `tests/test_knowledge_contracts.py::test_release_excludes_host_only_root_claude_context` 規定：有 `.claude-plugin/marketplace.json` 的樹不能有根目錄 `CLAUDE.md`。本 checkout 帶著 marketplace 模板產物。加 `CLAUDE.md` 會讓 windows-smoke 同等測試失敗。

**限制**：同步上游時若上游拿掉 marketplace.json 並加入 `CLAUDE.md`，再考慮 overlay，而不是自己先加。

## 2026-08-28：根目錄 vault 路徑加入 gitignore

**決定**：產品根 `.gitignore` 加上 `/wiki/`、`/inbox/`、`/.raw/`（只限 repo 根目錄）。

**理由**：產品契約說 checkout 不是用戶 vault，但 gitignore 先前只忽略 `.vault-meta/` 執行期檔。有人把筆記開在 checkout 裡時，`wiki/` 可以直接被 `git add`。根前綴不影響 `templates/vault/wiki` 與 `examples/sample-vault`。

**限制**：不忽略 `templates/` 或 `examples/` 底下的示範 vault。

## 2026-08-28：公開產物排除 docs/fork

**決定**：`config/release-allowlist.json` 的 `exclude_globs` 加上 `docs/fork/**`。

**理由**：`docs` 在 `include_roots`，否則 `release build` 會把本 fork 的繁中維護文件打進公開 zip。這不是產品文件。

**限制**：這是對產品 allowlist 的已記錄 fork 修正。merge 上游時若該檔被重寫，要把這條 exclude 加回去。

## 2026-08-28：CODEOWNERS 改掛本 fork

**決定**：根目錄 `CODEOWNERS` 改為 `* @SanHsien`。產品行為貢獻仍寫在 overlay 文件裡，請去上游。

**理由**：本線不回貢。GitHub 在 fork 上仍向 `@AgriciDaniel` 要求審查，對方不是本 repo collaborator，Dependabot／外部 PR 會卡死。這是 fork 操作檔，不是 marketplace 身份。

**限制**：該檔仍在 release `include_files`。本線不代發產品 zip；若有人用本 checkout 跑 `release build`，產物會帶 SanHsien。plugin.json／marketplace 不改。

## 2026-08-28：issue 模板標明不要開產品到這個 fork

**決定**：`bug_report.md` 與 `feature_request.md` 開頭加上 overlay，指向上游產品 repo 與本線 `FORK.md`。

**理由**：`config.yml` 已關掉空白 issue，但有人仍可能從舊連結開模板。模板本身也要寫清楚。

## 2026-08-28：公開產物排除 overlay workflow

**決定**：`release-allowlist.json` 再排除 fork 的 `fork-maintenance.yml`、`upstream-check.yml`、`dependency-freshness.yml`、`codeql.yml`、`dependabot.yml`。

**理由**：`.github/workflows/*.yml` 與 `.github/*.yml` 會把維護骨架打進公開 zip。產品 `test.yml` 與 `FUNDING.yml` 仍進去。

## 2026-08-28：宿主指示檔加 overlay

**決定**：`GEMINI.md`、`.github/copilot-instructions.md`、`.cursor/rules/claude-obsidian.mdc`、`.windsurf/rules/claude-obsidian.md` 開頭加上 fork overlay。產品正文與「Public canonical」上游 URL 保留。

**理由**：與 `AGENTS.md` 同一類宿主入口。不改寫產品規則。

## 2026-08-28：公開產物排除 fork-only cursor 規則

**決定**：`release-allowlist.json` 排除 `.cursor/rules/no-upstream-pr.mdc`。

**理由**：`.cursor` 在 `include_roots`。那條規則只防本線誤開上游 PR，不該進產品 zip。產品 `.cursor/rules/claude-obsidian.mdc` 仍進去（開頭 overlay 與 `AGENTS.md` 同類）。

## 2026-08-28：不啟用 Dependabot 自動合併

**決定**：Dependabot 只開 PR；CI 與人工讀 diff 通過後才合併。

**理由**：開發依賴只有 pytest / ruff，體積小，但自動合併仍會跳過「讀 diff」這一步。

## 2026-08-29：上游檢查補上 PR 與 issue 兩個面向

**決定**：`check_upstream_updates.py` 補上以 `--state all` 收集上游 PR／issue 的邏輯，
`upstream-check.yml` 補 `GH_TOKEN: ${{ github.token }}`，新增 `tests/test_upstream_updates.py`。
Baseline 既有的水位不動。

**理由**：`docs/UPSTREAM.md` 早就寫著「四個面向都要看」，`upstream_baseline.json` 也記著
`reviewed_pr_through` 與 `reviewed_issue_through`——但**沒有任何程式讀那兩個欄位**，檢查器只比對
commit 水位。那兩個面向不是「查過沒發現」，是根本沒查，而每週的排程報告長得跟查過一樣綠。
這是艦隊層級的問題：24 個 fork 裡 21 個都這樣（`SanHsien/repo-fleet-ops` 的 `docs/INCIDENTS.md`
第十條）。參考實作是 `SanHsien/harness-guard`。

三個性質，缺一不可：

- **`--state all`**：只查 `open` 看不到「開了又關、沒有合併」的 PR，而那正是「上游拒收、但可能對
  本 fork 有價值」的一類——已合併的遲早會經由 commit 抵達，被關掉的永遠不會。
- **`gh` 失敗時回 `None` 不回 `[]`**，報告寫 `Not checked` 並 **fail closed**（exit 2）。
  「沒查到」和「沒有」在綠色報告裡長得一樣，只有一個是真的。
- **`GH_TOKEN`**：`gh` 在 Actions 裡沒有憑證就列舉不到，配上 fail closed 會讓紅燈的意思變成
  「檢查器壞了」而不是「上游有東西」。

**證據**：落地後實跑 `python tools/check_upstream_updates.py`，三個面向都印出水位與待辦數；
本 repo 的 gate 全綠。

**已知代價**：水位以上真的有東西時，每週的 upstream-check 會回 exit 1。那是它該做的事——先前的
綠燈不是「沒有待辦」，是沒有人看。

**觸發條件**：報告列出項目時逐筆讀 diff、把採用／略過理由寫進本檔，然後才推進 baseline 的水位。


## 2026-08-30：上游 PR #182 採用（設定釘死），但前提在本 fork 不成立

**決定**：採用 `newLinkFormat: "absolute"` 到 `templates/vault/.obsidian/app.json` 與
`examples/sample-vault/.obsidian/app.json`。水位推進到 `reviewedPrThrough: 182`。

**上游的理由，以及它在這裡為什麼只對一半**：上游 PR 說「本產品每一個處理連結的地方都用精確的
vault 相對路徑解析、沒有模糊比對，所以 Obsidian 預設的 shortest-path 連結對其他工具而言無法解析，
一旦有第二個檔案同名還會**靜靜地指錯**」。

前半在本 fork 成立（設定確實沒釘），後半不成立。實查 `claude_obsidian/lint_engine.py`：

- `_LinkIndex.resolve()`（第 595 行起）先試精確路徑，**失敗時對無斜線的連結回退 `by_basename`**，
  對含路徑的連結回退後綴比對。所以 Obsidian 插入的 `[[Foo]]` 在這裡解析得到。
- 它回傳的是**候選清單**不是單一目標，同名碰撞會進 `ambiguous_targets`（第 954 行起）並列為
  lint 分類，不是靜靜選一個。
- `scripts/boundary-score.py` 更直接：註解寫明「Folder-qualified links like `[[notes/Foo]]`
  resolve to Foo.md by stem」，本來就是 stem 解析。

上游點名的另外兩個元件（resync scripts、terminology linker）本 fork 沒有。

**所以這是預防不是修錯**：本 fork 不會因為那個設定沒釘而指錯連結，但釘了可以從源頭消除歧義，
而不是事後偵測。兩行設定、零風險，採用。

**測試放哪**：上游把測試放 `tests/test_setup_vault.py`（驗**產生出來的** vault）——那份保留，
但它會透過 bash 執行 `bin/setup-vault.sh`，在 Windows 跑不起來（本機 10 條全紅，與本次改動無關），
也不在 `tools/dev_check.ps1` 的 portable 清單裡。所以另外在
`tests/test_package_validation.py` 加一條驗**出貨的樣板檔**——那份在 fork gate 裡真的會跑。
兩者驗的是不同性質：輸入樣板 vs 產出結果。

**證據**：fork gate 全綠（overlay pytest 46 passed、五份 portable test 全過、package validate、
連結檢查）。

**觸發條件**：若哪天把 `resolve()` 的 `by_basename` 回退拿掉、改成只認精確路徑，上游那句「靜靜
指錯」就會在這裡成立，那時要重讀這條。


## 2026-09-30：上游審查（28 commit / 3 PR / 7 issue，至 v2.2.0）

本 fork 與上游歷史無共同祖先，產品檔與 `ad67087` 逐位元組相同，所以採用方式是「對上游 commit
的 diff 做 `git apply`」（排除 CHANGELOG／.gitignore），不是 merge／cherry-pick。

**採用（4 組，fork gate 全綠）**

| 上游 commit | 內容 | 理由 |
| --- | --- | --- |
| `700957d`, `a432fc5`（squash #178/#180） | tests 對 stdout 設 UTF-8；`contextual-prefix.py` 解析 CRLF frontmatter | Windows-first，CRLF 檔案在本 fork 是常態 |
| `6621c19` | `capture.py` 拒絕數字／十六進位 loopback 主機寫法 | 安全修正，只動 capture.py＋測試 |
| `ca5e902` | `--force-stale-lock` 可回收死亡 owner、容忍 mtime 抖動 | 鎖修正，Windows mtime 精度相關 |
| `8b8f0fd`（僅 `transaction.py`＋測試） | 確認讀取需逐位元組相同 | 鎖修正；`.mcp.json` 的 .gitignore 行未採（貢獻者環境用，與產品無關） |

**adoption pending（不在本輪採）**

- `88c3a2c`（bin/→scripts/ 搬遷，30+ 檔）、`b9f5cfe`（skill 錨點，15 檔）、`9231d4a`（lint `--exclude`）、
  `98fdbf6`（gitignore 候選過濾）、`b250c19`/`5837ba4`（page-type 詞彙）：大型／跨檔重構，牽動 overlay 與
  `RELEASE_MANIFEST`；需逐檔 diff 與本地驗證。觸發條件：下次要碰 lint 或 setup 腳本時一併移植。
- issue #183/#184（lint 走進 `.claude/`、無排除機制）：與 `9231d4a` 同一組，待該組移植。

**略過**

- `72d5ea0`、`c6ac45f`、`508d062`（ZCode host adapter）：本 fork 未支援該主機，not-applicable。
  **已被取代**：2026-10-25 整批採用 v3.0.1 時這個 adapter（`ZCODE.md`、`--host zcode`）一併進來；
  後續處理見 2026-11-20 段。
- `de69799`（python3 需求文件）、`891214f`（credit）、`e18e023`/`882947c`（wiki-ingest 文件連結）、
  `a154774`/`ccd0c61`（#182，已於 2026-08-30 採用）、`de39db6`/`9c640c0`/`32ac5a0`（v2.2.0 版本／manifest，
  fork 自有 manifest）、`31cc748`/`012fd2d`/`3be2974`/`01a912d`/`cd43681`（squash 重複）：文件、版本或已涵蓋。
- PR #185（cue-omni-reader 推廣文件）：upstream-only 第三方服務宣傳。#186／#187：上述 commit 的合併容器。
- issue #188–#192：上游設計討論／功能請求，無本 fork 獨有缺陷；#190、#191 為 lint 解析器行為，隨 lint 組一起
  重看；#192（16 MB 讀取上限）為 by-design 提問，follow-upstream。

## 2026-10-25：上游審查（69 commit / PR #188–#210 / issue #193–#200，另含已合併的 #201–#209，至 v3.0.1）

fork 產品檔與 `ad67087`＋上次採用的 4 組修正逐位元組相同，且與上游無共同祖先，所以改以
`git merge-recursive ad67087 -- HEAD upstream/main` 做明確基底的三方合併，取代逐 commit `git apply`。
先前「adoption pending」那一組（bin/→scripts/ 搬遷、skill 錨點、lint `--exclude`、gitignore 候選過濾、
page-type 詞彙、issue #183/#184）都已含在 v3.0.x 內，一併落地，不再逐項移植。

**採用（整批產品樹，v3.0.1）**

- `887f63e` 起的 hardening（#203/#204）：交易日誌與回復、ledger 容量、lint 引擎重寫、Ollama／contextual-prefix
  提供者、workflow／retrieve 評測、plugin 名稱還原（#206，3.0.1）。對本 fork 有實益的 Windows／平台相關項：
  `a986a4e`（沒有 `os.killpg` 時停止逾時探測）、`9cfccac`（hook 快速路徑輸出 UTF-8）、`dda3489`（TLS 逾時與保留名）。
- issue #196（Windows 上 SessionStart／Stop hook 逾時，無操作路徑仍要匯入整個 CLI）：上游 3.0 的 hook 快速路徑已不
  匯入完整 CLI，本機實測 `hook session-start` 約 0.1–0.2 秒、`hook stop` 約 0.14–0.18 秒。
- fork 自有保留：README 頂部 overlay 與 agent-relay 段、`.gitignore` 的 vault 路徑、`CODEOWNERS`、fork workflow、
  `codeql.yml` 保留本線版（python 單語言、`security-extended`；action 釘版 checkout v7.0.1／codeql-action v4.37.4，其中 codeql-action 比上游 v4.38.2 舊，交給本線 Dependabot 週更）、
  `newLinkFormat: absolute` 與其測試（#182）。`GEMINI.md` 維持刪除（維護者 2026-10-24 指示，單一 `AGENTS.md`）。
- 調整：`tests/test_benchmark_tools.py` 上游已刪除，Windows gate 清單（`tools/dev_check.ps1`、
  `fork-maintenance.yml`）改為對齊上游 `windows-smoke` 的 `tests/test_ollama.py`；
  `tools/test_fork_overlay.py` 的 README 斷言改驗新版英文 README 的穩定標題（`Your AI second brain for`、`## Install`、`## FAQ`），
  CLI 範例已移出 README。

**不採**

| 項目 | 理由（可查證） | 觸發條件 |
| --- | --- | --- |
| PR #210（lint 解析 NFC／NFD） | 上游**未合併**。針對 macOS／iCloud 的 NFD 檔名；本 fork 以 Windows 為主，NTFS 檔名不會被正規化成 NFD，缺陷不是本線的 | 上游合併，或本線 vault 出現 NFD 檔名 |
| PR #202（內容管線工具與 deep-review skill） | 上游**未合併**。新增 20 多支影片／投影片腳本與 capabilities 變更，是功能擴充不是修正 | 上游合併且本線有使用需求 |
| PR #205（github-actions 升級） | 只是 action 版本升級（改 `codeql.yml`、`test.yml`），不是缺陷修正；`test.yml` 目前沿用上游 v7.0.0 釘版，本線 Dependabot 會自行開同類 PR | 本線 Dependabot PR 出現時照 CI 全綠＋審查合併 |
| `dependabot.yml`、`codeql.yml` 上游版 | 本線 Dependabot 含 pip 生態與台北時區排程；`codeql.yml` 只掃 python 且以 SHA 釘版，上游多一個 `actions` 語言矩陣；上游 `dependabot.yml` 的 `cooldown: 14 天` 也刻意不採（本線 Dependabot 沒有冷卻期，由新鮮度檢查與審查把關）| 若要掃 workflow 本身再比較 |
| issue #197（PrompTown 授權請求） | 上游推廣／授權對話，與本 fork 無關 | 無 |
| issue #200（flat vault 掃 0 頁）、#193、PR #194/#195/#198/#199（已關閉） | #200／#193 已於 3.0 修正；#194/#195/#198/#199 關閉未合併：#195 是 Haiku 5.5 模型名，3.0 已含 `claude-haiku-5-5`（見 `tests/test_contextual_prefix.py`），其餘為多語系與 canvas 索引，不對應本 fork 獨有缺陷 | 無 |

**水位**：commit `2e54556`（v3.0.1 後的 star-history 合併）、PR 210、issue 210。

## 2026-10-30：上游審查（0 commit / PR #211–#215 / issue #212）

上游 `main` 無新 commit，tip 仍為 `2e54556`。審查水位 210 之後的 PR #211–#215 與 issue #212。

**採用**：無。

**不採**

| 項目 | 理由（可查證） | 觸發條件 |
| --- | --- | --- |
| PR #211（github-actions 升級） | 上游**未合併**。與 PR #205 前例相同，僅為 GitHub Actions 版本升級（`actions/checkout` 7.0.0→7.0.1、`codeql-action` 4.38.2→4.38.3、`setup-python` 6.3.0→7.0.0），非缺陷修復；本 fork 的 GitHub Actions 版本由本線 Dependabot 排程 PR 自行管理，不從上游 PR 採用 | 本線 Dependabot PR 出現時照 CI 全綠＋人工審查合併 |
| issue #212、PR #213（limits.py 延遲註解以相容 Python 3.9） | 上游**未合併**。`claude_obsidian/limits.py:11` 的 `ledger_capacity_message` 使用 `int \| str` 聯集語法且未加延遲註解，導致 Python 3.9 在模組載入期求值失敗；但本 fork 支援矩陣與 CI 僅針對 Python 3.11–3.14（`.github/workflows/test.yml:25`），本機開發與執行環境均為 3.11+，不影響本線運作。依 fork 原則（產品樹以上游為準，fork 僅加 overlay），不在上游合併前提前分歧改寫產品樹 | 上游合併 PR #213 或釋出新 release，或本 fork 產生相容 Python 3.9 之實際需求 |
| PR #214、PR #215（主機中立 workspace 設定與環境變數重構） | 上游**未合併**且作者已自行關閉（作者表示轉至獨立儲存庫開發）。PR 試圖將專案設定檔（`.claude-obsidian.json` → `.obsidian-wiki.json`）與環境變數（`CLAUDE_OBSIDIAN_*` → `OBSIDIAN_WIKI_*`）大規模改名，屬重大破壞性變更（breaking changes），且非上游官方架構方向，本 fork 亦無需求 | 無 |

**水位**：commit `2e54556`、PR 215、issue 212。

## 2026-11-02：依賴新鮮度（pytest 9.2、ruff 0.17）

**問題**：10-25 整批併入上游 v3.0.1 後，首次手動觸發 `Dependency freshness`（run 41171416050，2026-10-31）起即因 `pytest>=9.1`（PyPI 9.2.0）、`ruff>=0.16`（PyPI 0.17.3）待審而紅；2026-11-02 的 run 41379320363、41446466790 同樣失敗。

**決定**：兩者都記為 deferral（`.github/dependency-deferrals.json`），下限不動。下限是相容承諾，不是靜音鍵；`>=9.1`、`>=0.16` 本來就涵蓋新版本。

**證據**：以 pytest 9.2.0、ruff 0.17.3 實跑 `python -m pytest tools -q`（48 passed）與 `ruff check --select E9,F --target-version py311 tools`（clean）。

**觸發條件**：PyPI 出現 pytest 9.3 或 ruff 0.18 時 deferral 自動失效，重新審查。

## 2026-11-20：ZCODE.md 補 overlay、根目錄 release manifest 定位、連結檢查補漏

來源：2026-11-20 增量審查（`cacbcc8..ab3dd42`）的 F-1、F-5、F-6。

**ZCODE.md 加 overlay（F-1）**

- **決定**：`ZCODE.md` 開頭加上與其他宿主指示檔同類的 fork overlay，產品正文與 Public canonical
  上游 URL 保留。`tools/test_fork_overlay.py::test_host_instruction_files_have_fork_overlay` 改成從內容
  探索宿主指示檔（凡是提到 `AGENTS.md` 的追蹤檔，不限措辭；已知的非宿主檔列在測試的
  `NOT_HOST_FILES`，新檔預設當宿主檔，fail closed），不再手寫宿主清單。
- **理由**：`GEMINI.md` 是本 fork 依維護者 2026-10-24 指示刪除的（上游仍保留），`ZCODE.md` 則是
  v3.0.1 帶進來的上游 adapter，而且在 `config/release-allowlist.json` 的 `include_files`。刪 `GEMINI.md`
  時測試只從清單拿掉一項，沒有人把新的 adapter 補進去，R-15 對它已經沒有保護。手寫清單會再漏，
  所以改成探索；探索結果另外斷言至少含已知的四個檔，避免「什麼都沒找到所以全過」。
- **不採的另一案**：只靠 `ZCODE.md` 第 3 行導向 `AGENTS.md`。那是間接保護，跟 copilot／cursor／windsurf
  的處理不一致。
- **觸發條件**：上游新增或改名宿主 adapter 時，探索會自動要求它帶 overlay；測試紅了就補 overlay，
  不要改測試。

**根目錄 `RELEASE_MANIFEST.json`／`SHA256SUMS` 是上游快照（F-5）**

- **決定**：不重新產生，維持與上游逐位元組相同；在 `FORK.md` 的差異表註明它們是上游 release 的快照，
  不代表本 fork 的檔案樹。
- **理由**：兩檔是上游 release `b5f4fd0` 的產物（`source_commit`），本 fork 不發 release（`ROADMAP.md`
  刻意不做、2026-08-28 CODEOWNERS 段）。`claude_obsidian/release.py` 的 `GENERATED_NAMES` 在 build 時
  一定重新產生這兩檔，根目錄版本不會進產物。用本線工具重產會讓產品檔跟上游分歧，而且每次 overlay
  改動都要跟著重產，換到的只是一份沒人用的雜湊表。2026-11-20 實查（含本次 `ZCODE.md` overlay）：264 筆中
  `GEMINI.md` 缺檔、20 筆雜湊不符，全是 overlay 檔或已記錄的 fork 修正。
- **觸發條件**：維護者決定發布本 fork 自己的 release 時，由 `release build` 產生並改由本線維護。

**連結檢查補掃 `AGENTS.md`、`ROADMAP.md` 與宿主指示檔（F-6）**

- **決定**：`tools/check_links.py` 的掃描清單加入 `AGENTS.md`、`ROADMAP.md`、`ZCODE.md`、cursor 與 windsurf
  規則檔；程式碼區塊與 inline code 裡的連結語法不檢查；HTML `src` 屬性不做標題切分。
- **理由**：`GEMINI.md` 併進 `AGENTS.md` 後，`AGENTS.md` 是帶 overlay 相對連結的主要宿主檔，`ROADMAP.md`
  是 fork 自有檔，兩者都沒掃。補掃 `ROADMAP.md` 會撞上它自己記著的 `<img src="a b.png">` 誤報，所以
  路線圖那一列一併做掉。本檔是 fork 自有版本，與 repo-fleet-ops 的 `tools/check_links.py` 不同（後者
  掃全部追蹤的 Markdown），所以在這裡修。

## 2026-11-22：上游審查（0 commit / PR #218–#219 / issue #216–#217）

上游 `main` 無新 commit，tip 仍為 `2e54556`。審查 PR #218–#219 與 issue #216–#217：

| 項目 | 結論 | 理由（可查證） | 重看條件 |
| --- | --- | --- | --- |
| PR #218（`fix: run Obsidian lifecycle hooks in Codex`） | **拒絕** | 上游已於 `2026-11-22T02:45:02Z` 未合併關閉（`CLOSED`, `mergedAt: null`, head `ad9ba256dd43b4e34b969d1efae111e860641c26`）；改動橫跨 `README.md`、`docs/install-guide.md`、`config/product-contract.json`、`config/release-allowlist.json`、`claude_obsidian/package_validation.py`、`claude_obsidian/release.py` 與 `.codex-plugin/plugin.json` / `hooks/codex.json`。依 fork 原則不在上游合併前自行擴寫產品樹與外掛契約 | 上游重新開啟並合併 Codex lifecycle hooks 支援，或維護者明確要求在 Codex 掛載該外掛 hook |
| PR #219（`feat(bm25): normalize Arabic diacritics, tatweel, and Alef variants in scripts/bm25-index.py`） | **延後（釘進 `monitored`）** | 上游仍為 `OPEN`（head `24706a1bce75a0b16738f5337352caf343e77600`）；僅針對含阿拉伯文字串於 `scripts/bm25-index.py` 的 `tokenize()` 做音符／tatweel／Alef 正規化（無測試檔、對非阿拉伯文為 no-op，安全檢視無異常）。本 fork 目前無阿拉伯文 vault 需求，不在上游合併前提前分歧改寫 `scripts/` 產品樹 | 上游合併／關閉／更新 head SHA（由 `monitored` 監看），或本 fork 出現阿拉伯文 vault BM25 檢索需求 |
| issue #216（`[feature] Opt-in Firecrawl runner for the url capture adapter`） | **拒絕** | 第三方團隊（Firecrawl）提出之功能提案（`OPEN`，尚無實作）；建議將 URL 送往外部託管端點 `api.firecrawl.dev`（`/v2/scrape`）抓取，連提案本身亦承認無法滿足 `PRIVACY.md` 本機 DNS pinning 與重定向驗證規範。新增外部網路端點與第三方服務依賴，不符本 fork 本機優先／零外傳原則 | 上游正式採納並實作且不破壞預設無網路核心，且維護者明確需要託管網址抓取 |
| issue #217（`Scaling issues under automated capture`） | **拒絕（不在本 fork 提前改寫產品樹）** | `OPEN`（Linux `bwrap`／systemd 8,000+ 頁自動化擷取回報）。實查現行 `v3.0.1` 程式碼：`claude_obsidian/transaction.py:1394` `_process_alive` 仍以 `os.kill(pid, 0)` 判活且 `PermissionError` 回傳 `True`、`claude_obsidian/hook_adapter.py:29` 具 `MAX_TRANSACTION_SCAN = 256`、`scripts/contextual-prefix.py:415` 具 `stale_chunks_for_page`；但本 fork 原生 Windows 禁止寫入 vault（僅 WSL 可寫），且四項建議涉及跨平台鎖識別、journal prune 指令與 chunk 索引格式，屬應由上游統一演進之核心架構變更 | 上游釋出對應修補 PR 或新版本，或維護者在 WSL 自動化擷取實務遭遇鎖卡死／掃描退化 |

**水位**：commit `2e54556`、PR 215 → 219（`pr#219` 釘進 `monitored`）、issue 212 → 217、`reviewed_date` `2026-11-22`。

## 2026-11-24：GitHub 因 Actions 用量過大停用本 fork 的 workflows；重新啟用前削減 push 觸發

**原因**：GitHub 以 Actions 用量過大為由停用本 fork 的 workflows（AIHOT、OpenMontage、reverse-skill 於 2026-11-23 同案，做法見 AIHOT 提交 `713caec`）。每次 push 都跑 Hermetic verification（2 OS × 4 個 Python 版本共 8 個 job）、Fork maintenance（2 OS）與 CodeQL，連只改維護紀錄的提交也跑。

**決定**：
- `test.yml`：push（僅 main）對只改 `ROADMAP.md`、`REVIEW.md`、`FORK.md`、`NOTICE.md`、`upstream-review-report.md`、`docs/fork/UPSTREAM.md`、`docs/fork/DECISIONS.md`、`tools/upstream_baseline.json` 的提交略過。
- `fork-maintenance.yml`：原本就有 `paths` 白名單；從中移除 `FORK.md`、`NOTICE.md`、`REVIEW.md`，並以 `!` 排除 `docs/fork/UPSTREAM.md`、`docs/fork/DECISIONS.md`、`tools/upstream_baseline.json`（它們仍屬 `tools/**`、`docs/fork/**` 範圍）。
- `codeql.yml`：push 只在 `**/*.py` 或該 workflow 變動時跑；排程（每週一）不變。
- `pull_request` 一律不加篩選，必要檢查不會卡在 pending；紀錄類改動仍由 PR 與下一次程式碼 push 涵蓋。
- `upstream-check.yml` 不改：push 已限 main 且只在檢查器、`upstream_baseline.json` 與 workflow 本身變動時觸發，排程每週一次。

**還原**：移除標有 `Fork patch (docs/fork/DECISIONS.md 2026-11-24, Actions usage)` 的篩選。
**重審條件**：重新啟用後用 `gh run list` 量一次，若仍被限制再降頻或縮小 push 範圍。

## 2026-12-25：整批併入上游 v3.1.1（`2e54556..fa71569` 17 筆、PR #221–#241、issue #220–#229）

**採用**：v3.1.0 與 v3.1.1 全部產品改動。內容是交易與鎖的穩定性、路徑限制、`SessionStart` 不再讓不受信任的
repo 繞過指定 vault、清除不可見控制字元、`hot.md` 不再於開場自動讀取、lint 長行效能，以及 Windows 可攜測試擴充。
全 diff 掃過下載執行指令、`eval` 與新外連網址：命中皆為文件連結、本機位址或測試樣本。

**合併時保留的 fork 差異**：
- `codeql.yml`、`CHANGELOG.md` 的 fork 內容保留；`codeql.yml` 釘選升到 4.39.7。
- `GEMINI.md` 維持刪除，`config/product-contract.json` 移除兩處對它的引用，否則合約檢查會報缺檔。
- `RELEASE_MANIFEST.json`／`SHA256SUMS` 隨上游移除（上游改為只在發版時產生），`FORK.md` 對應說明一併刪除，
  2026-11-20 的 F-5 裁決不再適用。

**使用者影響**：BM25 索引格式由 2 升到 3，既有 vault 要執行一次
`python scripts/bm25-index.py --vault <VAULT> build` 重建索引。

**延後**：上游未合併的 PR #224–#228、#230–#235、#238–#241，等上游合併後經 commit 軸採用；只看標題與改動範圍，
未逐筆讀 diff。#239、#240 是 4.0.0 大改版（276 檔與 88 檔）。#230（舊主控台輸出 UTF-8）與 Windows 有關，
若本 fork 實際遇到亂碼可提前移植。issue #220、#223、#229 分別對應 #224、無需求、土耳其文斷詞，不處理。

**水位**：commit → `fa71569`、PR 219 → 241（`pr#219` 已由上游合併，移出 `monitored`）、issue 217 → 229。

## 2026-12-25：移除 `test.yml` 的 macOS 測試

本 fork 只維護 Windows。GitHub 的 macOS 執行器常常排不到，工作等滿 15 分鐘就失敗，讓沒有問題的提交變紅。Ubuntu 測試與 Windows 測試保留。同步上游時不要把 macOS 帶回來。

## 2026-12-26：PR #242（Claude-Mem 跨對話記憶橋接）不採用

未合併的選用功能，把 vault 與第三方工具 `claude-mem` 接在一起。本 fork 沒有這個需求，也不增加會讀寫對話記憶的外部元件。上游合併後由 commit 審查接手。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。`test.yml` 的 `make test` 矩陣與 fork gate 的 Ubuntu 那一份已移除，保留 Windows 可攜測試與發行包重現檢查。代價：只支援 POSIX 的部分（dirfd 限制、fcntl、符號連結、bash 腳本）不再自動驗證；改到那些檔案時要自己在 WSL 跑 `make test`。同步上游時不要帶回來。

**重審條件**：要在 Linux 或 macOS 上實際使用時。
