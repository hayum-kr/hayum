# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static company homepage for 주식회사 해윰 (HAYUM), served at https://www.hayum.kr via GitHub Pages (`CNAME`). **Pushing to `main` deploys.** There is no build, lint, or test tooling — just `index.html`, `style.css`, and `Notice/*.html` (announcement fragments loaded into a modal via `fetch` by `loadAndOpenModal`).

To preview locally: `python -m http.server` in the repo root (needed because of `fetch`).

## Architecture

- `index.html` is a single page holding all sections (Philosophy … Contact, Notice, Dividend) plus all JS inline in one `<script>` block at the bottom. No frameworks. (Dividend charts were removed pending review; recover `renderCharts`/`loadChartJs` from git history, commit 506c3c9 or earlier.)
- **Dividend popup** is a self-contained IIFE in `index.html`. It has no visible section on the page: it opens when the footer "HAYUM" logo (`#dividend`) is clicked, loads data on open, and refreshes every 60s only while open. It shows A계좌 only (S계좌 operation ended 2026-11-30; it was removed from the page and `data/plan.json` was deleted at the owner's request — the old code is in git history, commit 75758ff). Both data sources are tabs of one public Google Sheet, fetched via the gviz CSV endpoint (`.../gviz/tq?tqx=out:csv&gid=`); counters tick every second (KST-based) while the popup is open (bottom sheet on mobile).
  - Forecast: `투자종목` tab (gid 877720878, `INV_URL`, `fetchHoldings()`/`parseHoldings()`, headers `계좌`,`코드`,`수량`,`DIV`). Only `계좌`=`A` rows (`SUM` rows skipped). Monthly = Σ 수량 × DIV; day = month/30, year = month × 12. Quantity 0 is a valid state (shows 0). A held row without DIV, or no A row at all, counts as a read failure: the previous values stay, or "-" before the first success. No deploy is needed when the sheet changes.
  - Actual dividends: `배당내역` tab (gid 1679568385, `RC_URL`), columns located by header name: `입금일자`, `종목명`, `배당금`, `배당계좌`; rows with `배당금`>0 only. Only rows whose `배당계좌` is `A계좌` or empty are used (top "실배당 (누적)", receipts section, monthly chart).
  - Distribution history is read from the sheet tab `주당배당금` (gid 1450146281, `DIST_URL`; columns `종목코드, 종목명, 배당락일, 지급일, 1주당(원)`; add one row per new distribution, no deploy needed). `mergeDist()` overlays it on `data/dist.json`, which now only supplies ETF display names/order, the `from` start date and a fallback history if the tab can't be read.
  - `data/dist.json`: per-ETF distribution history (`rows` of `{ex, pay, amt}`; append new ones, shown from `from`). Drives the "1주당 분배금 추이" section and the "종목별 다음 배당" section (`nextPay()`: per-ticker `PAY_RULES` (record date = last business day of month or the 15th, + T+N business days; KODEX moves T+2 → T+1 from the 2026-12-30 record date; `KR_HOLIDAYS` only covers through 2027, add new years), falling back to the old last-pay-day-of-month pattern for unknown tickers; amount = 수량 × DIV). `dm-mtd` = month-to-date expected; `fitLive()` shrinks the four live numbers to stay on one line.
  - Year selector (`#dm-years`, `yearSel`, `renderYears()`): buttons are generated from the years present in receipts/dist rows, so a 2027 button appears automatically once 2027 data exists. It filters the 실배당 cell, receipts total/avg, both charts and the per-ETF average distribution.
  - Yearly P&L table (`renderTax()`, `#dm-tax`): per year 수익(실제 입금 + `forecast()` 예상) − 비용(`비용내역` tab gid 145530704, `COST_URL`/`fetchCosts()`, columns `비용일자`/`비용`; months without entries and later years use the last-3-month average) = 순이익, 예상 세금 = 순이익 × `TAX_RATE` (11%, 법인세+지방소득세 가정, 결손이면 0). Shows current year .. +2. Ignores 원천징수 환급/결손 이월.
- Gotcha: gviz returns the first tab (Dashboard) with no error if a sheet *name* doesn't exist, so the page uses `gid`. If either tab is deleted/recreated, update the gid in `RC_URL` / `INV_URL`.
- Sheet is public; making it private breaks the Dividend section.

## Conventions

- Bump the `style.css?v=` query string in `index.html` whenever CSS changes (cache busting).
- Communicate in Korean. Commit/push only when the user explicitly asks to deploy ("배포해주세요").
- Deploy via `commit.bat` (pull --rebase → add -A → commit → push; cleans Google Drive `desktop.ini` junk in `.git`). From PowerShell:
  `Set-Location C:\dev\hayum; cmd /c 'echo.| "C:\dev\hayum\commit.bat" "메시지"'` (bash `cmd //c` fails).
- `handoff.md` is a gitignored local notes file with detailed sheet/calculation context; read it for deeper dividend-logic background.
- The user does not want sessions shared: avoid Artifact and Remote Control.
