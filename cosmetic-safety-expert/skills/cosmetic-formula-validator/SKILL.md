---
name: cosmetic-formula-validator
description: Validate cosmetic/skincare product formula spreadsheets (.xlsx) for submission to regulatory testing. This skill should be used when users upload a cosmetic formula table and ask to verify, check, validate, or audit the content — including INCI name consistency, Chinese-English correspondence, percentage summation, numerical accuracy, text formatting, and completeness checks.
agent_created: true
---

# Cosmetic Formula Validator

## Spreadsheet Layout

| Col | Header | Description |
|-----|--------|-------------|
| A | 序号 | Main ingredient sequence number (empty = sub-component row) |
| B | 标准中文名称 | Chinese ingredient name |
| C | INCI名称 | INCI English name |
| D | 原料含量(%) | Total ingredient % in formula |
| E | 原料中成份含量(%) | Component % within ingredient |
| F | 实际成份含量(%) | Actual % = D × E / 100 |
| G | 使用目的 | Purpose / function |
| H | 备注 | Remarks (CAS, usage notes) |

Multi-component ingredients: first row = main ingredient (has 序号), following rows = sub-components (no 序号). Sub-components **inherit** their parent's column D value for calculations.

## Workflow

1. **Read** the entire spreadsheet used range.
2. **Run all 10 rules**: P0 (1,2,3,4,9,10) = blocking; P1 (5,6,7) = warning; P2 (8) = info.
3. **Output** findings grouped by priority:

```
## 校验结果

### 🔴 P0 问题 (必须修正)
| # | 规则 | 位置 | 当前值 | 正确值 |

### 🟡 P1 问题 (建议修正)
...

### 🟢 P2 问题 (可选)
...

### 总结
- 通过: X/10 | P0: X | P1: X | P2: X
- 判定: [合格送检 / 需修正后送检]
```

---

## Validation Rules

### Rule 1 — INCI Name Consistency (P0)
Same Chinese name → identical INCI name (case & whitespace sensitive). Group by col B, compare all col C values.
- All INCI must be UPPERCASE, no mixed case
- `BUTYLENE GLYCOL` ≠ `BUTYLENEGLYCOL`
- E.g. 丁二醇 appears 3 times: first two = `BUTYLENE GLYCOL`, third = `BUTYLENEGLYCOL` → flagged

### Rule 2 — INCI Name Format (P0)
- Words separated by space: `BUTYLENE GLYCOL` ✅ / `BUTYLENEGLYCOL` ❌
- Half-width `()` only: `(AND)` ✅ / `（AND）` ❌
- Half-width `-` only: `PEG-100` ✅ / `PEG－100` ❌

### Rule 3 — Chinese-English Name Correspondence (P0)
Chinese name must match INCI name accurately.
- Latin annotation in brackets must match INCI genus/species
- Plant part (根/叶/全株 etc.) must correspond in both names
- Sub-component CN/EN pairs must match
- `马齿苋（PORTULACA OLERACEA）提取物` ↔ `PORTULACA OLERACEA EXTRACT` ✅

### Rule 4 — Component Percentage Summation (P0)
Per main ingredient group (non-empty col A): sum of sub-component col E must = **100%** ±0.1.
- E.g. #6: 85+10+5=100 ✅; #4: 99.9+0.1=100 ✅

### Rule 5 — Actual Percentage Verification (P1)
Every row: **col F = col D × col E / 100** (±0.001). Sub-component rows inherit col D from parent main ingredient.

### Rule 6 — Chinese Text Norms (P1)
- Use Chinese punctuation (`：`, `，`, `。`) in Chinese content, not English equivalents
- No leading/trailing spaces in Chinese fields or title row
- Full-width `（）` acceptable only for annotating Latin in Chinese names

### Rule 7 — Remarks Field Format (P1)
- CAS: `CAS号: 68551-17-7` (space after colon) ✅ / `CAS号:68551-17-7` ❌
- Usage: `使用部位：全株` (use Chinese colon `：`)
- Same data type = same format throughout

### Rule 8 — Numeric Value Format (P2)
- No trailing spaces in numeric cells (e.g. `70 ` → `70`)
- Percentage columns: numbers only, no `%` symbol
- Empty cells must be truly empty, no residual characters

### Rule 9 — Completeness (P0)
- 序号 starts at 1, consecutive, no gaps
- 标准中文名称, INCI名称, 使用目的 are mandatory for every main ingredient row

### Rule 10 — Total Formula Percentage (P0)
Sum col D for all main ingredient rows (non-empty 序号) must = **100%** ±0.5.
