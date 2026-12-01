# Nova Finance OS 1.5.036 — Drawings taken

**What changed**
- The "Loan outstanding" box on the home page is now **Drawings taken**: a lifetime total of everything recorded under the category "Owner Drawings".
- It never changes with the period buttons (MTD, LM, YTD and so on).
- Tap it to see each drawing with its date and the running total.
- Drawings lower Cash at bank but are not an expense, so sales and profit are not affected.
- The loan is still shown on the Balance page; if one is ever outstanding again, the Drawings sheet mentions it.

**How to record a drawing**
- + Add → expense → category "Owner Drawings".

**Upload**: index.html and sw.js (both 1.5.036). No database change.

**Tests**: 46/46 passed, run twice (new test 45).
