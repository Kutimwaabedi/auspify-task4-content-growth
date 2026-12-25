# Daily Data Analytics Tips

Short, practical notes for people learning data analytics. New tips are added regularly.

## Tip 001 — Clean your data before analysing it

**Why it matters**

Poor-quality data can produce misleading totals, charts, and business decisions. Before analysing a dataset, check whether it is complete, consistent, and correctly formatted.

**Practical checklist**

1. Check for missing values in important columns.
2. Look for duplicate records, but confirm what makes a row genuinely duplicated before deleting anything.
3. Standardise dates, category names, and text formats.
4. Check numeric columns for impossible or unexpected values.
5. Keep an untouched copy of the original dataset.

**Excel example**

Use `COUNTBLANK(A2:A100)` to count blank cells in a range. Use `COUNTIF(A2:A100,A2)` to investigate repeated values, then determine whether those repetitions are valid before removing rows.

**Common mistake**

Deleting every repeated ID automatically. An order ID, for example, may appear on multiple rows because one order contains several products. Understand the meaning of each row before removing duplicates.

**Mini challenge**

Choose a small dataset and write down three data-quality issues you find before creating any chart.

---

*Author: Kutimwa Abedi | Business Analytics & Data Analytics learning notes*
