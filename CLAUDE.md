# CLAUDE.md — Agribank Chi Nhánh Lâm Bình 8107

## Project Overview

This is a **single-file HTML5 financial analysis web application** for Agribank's Lâm Bình branch. It is a zero-build, zero-dependency (beyond CDN resources) tool used by loan officers to analyze credit worthiness, generate amortization schedules, print VietQR codes, and look up banking Q&A.

**Language**: Vietnamese (vi-VN)  
**Currency**: Vietnamese Dong (VND)  
**Regulatory context**: Vietnamese banking regulations (TT 39/2016, TT 11/2021 NHNN)  
**Copyright**: © 2026 Võ Văn Thái — All rights reserved. No copying, modification, or redistribution without written consent.

---

## Repository Structure

```
Agribank-Chi-Nhanh-Lam-Binh-8107/
└── index.html          # Entire application (169 KB, ~636 lines)
```

This is intentionally a **monolithic single file**. There is no `src/`, no `package.json`, no build system, no test runner, and no CI configuration. All HTML, CSS, and JavaScript live inside `index.html`.

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 (semantic, data-attributes) |
| Styling | Inline CSS with CSS custom properties (theming) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | Chart.js (CDN) |
| Icons | Font Awesome 6.4.2 (CDN) |
| File parsing | Client-side XLSX/JSON |
| AI integration | Google Gemini API (user-supplied key) |
| Deployment | Static file hosting (no backend) |

---

## Application Features

### Tab 1 — Phân tích cho vay (Loan Analysis)

**Personal Finance inputs:**
- Net income (default 30,000,000 VND), other income, living expenses
- Marital status, number of dependents
- Cost-of-living index by region (configurable)
- Date of birth, occupation

**Loan Detail inputs:**
- Loan purpose: business, real estate, vehicle, consumption
- Collateral type: secured / unsecured
- Property value, down payment, loan term (1–360 months)
- Repayment methods: REDUCING, ANNUITY, BULLET, CUSTOM
- Insurance amount & months (ABIC)
- Grace period (ân hạn), disbursement date, repayment day

**Interest Rate Management:**
- Promotional rate packages (editable via modal)
- Floating rate input

**Results / Output:**
- KPI cards: first-month payment, DSR, LTV, total interest
- Cash-flow assessment with visual notes
- AgriBot AI card (Gemini-powered)
- Bar chart and doughnut chart (cash-flow breakdown)
- Full amortization table with Excel and PDF export

### Tab 2 — Tra cứu câu hỏi (Q&A Lookup)

- Upload `.xlsx` or `.json` question banks
- Keyword search with answer toggle
- Source filtering and question count

### Tab 3 — In QR VietQR (QR Printing)

- VietQR account and holder name input
- Amount and transfer message
- Multiple info lines
- Print layouts: single, 2×2, or 4 QR codes per page

### Overdue Interest Calculator

- Overdue principal, rate, and period input
- Three-component interest penalty: within-term, overdue, late-payment
- Debt classification per TT 11/2021/TT-NHNN
- Reserve provision calculation

### Other Features

- Dark/light mode toggle (CSS custom properties)
- Responsive layout (breakpoints down to 380px)
- AgriBot chatbox (fixed bottom-right, Gemini API)
- Admin contact panel (collapsible bottom-left)

---

## Key Financial Calculations

The app performs all calculations client-side:

- Monthly income/expense reconciliation
- DSR (Debt Service Ratio)
- LTV (Loan-To-Value) ratio
- Amortization schedules: equal-principal (giảm dần), annuity (đều), bullet (cuối kỳ), custom
- Insurance premium (ABIC)
- Overdue interest with TT 11/2021 penalty tiers
- Debt classification thresholds (nhóm nợ)

---

## Security / Hardening

The file intentionally prevents inspection:
- DevTools keyboard shortcuts blocked (F12, Ctrl+Shift+I/J/C)
- Right-click context menu disabled
- Ctrl+U (View Source) blocked
- Console output suppressed
- Ctrl+S and Ctrl+P are explicitly **allowed** (save/print needed for workflow)

**Do not remove or weaken these protections** — they are intentional IP protection measures.

---

## Development Conventions

### File editing

- **There is only one file to edit: `index.html`.**
- All CSS changes go inside the `<style>` block.
- All JS changes go inside `<script>` blocks (there may be multiple).
- Preserve the existing code-protection mechanisms (DevTools blocking, console suppression).

### Formatting & style

- Indentation: 2-space (match existing style in the file).
- Vietnamese identifiers and UI text are normal and expected — do not transliterate.
- Number formatting follows Vietnamese locale: dots as thousands separators, commas as decimal separators (e.g., `1.500.000` VND).

### Calculations

- Always follow Vietnamese banking regulations when modifying financial logic.
- The primary references are TT 39/2016/TT-NHNN (lending) and TT 11/2021/TT-NHNN (debt classification).
- DSR threshold is typically 50% (configurable); LTV thresholds vary by loan type.

### Exports

- Excel export uses SheetJS (or equivalent embedded library).
- PDF export uses `window.print()` with print-specific CSS, or a library like jsPDF.
- Do not break export functionality when modifying the amortization table structure.

### Charts

- Charts are rendered via Chart.js onto `<canvas id="barChart">` and `<canvas id="doughnutChart">`.
- Recreate/update charts with `chart.destroy()` before re-rendering to avoid duplicate canvas errors.

---

## Development Workflow

Since there is no build system:

1. **Edit** `index.html` directly.
2. **Test** by opening the file in a modern browser (`file://` or a local HTTP server).
3. **Verify** all three tabs work, charts render, and exports function.
4. **Commit** with a clear message describing what changed.
5. **Push** to the designated branch.

There are no automated tests, no linter, and no CI pipeline. Manual browser testing is the only validation method.

### Recommended local server (optional)

```bash
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

---

## Git Workflow

- **Working branch**: `claude/claude-md-docs-YgUPv`
- **Push command**: `git push -u origin <branch>`
- Single-commit history is normal for this repo.
- Commit messages should be in English or Vietnamese, clearly describing the change.

---

## External Services

| Service | Purpose | Config |
|---------|---------|--------|
| Google Gemini API | AgriBot AI assistant | User-supplied API key in UI |
| VietQR | QR code generation | Client-side, no API key needed |
| Font Awesome (CDN) | Icons | Hardcoded CDN URL in `<head>` |
| Chart.js (CDN) | Charts | Hardcoded CDN URL in `<script>` |

---

## What Not To Do

- Do not add a build system, bundler, or package manager — the single-file design is intentional.
- Do not add a backend — all logic must remain client-side.
- Do not remove the copyright notice or code-protection mechanisms.
- Do not change financial calculation logic without understanding the relevant Vietnamese regulation.
- Do not break Vietnamese locale formatting (number/date display).
- Do not add English UI text — the interface must remain fully Vietnamese.
