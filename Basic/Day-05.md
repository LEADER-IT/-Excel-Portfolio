# Basic Excel — Day 5

## Topic
Cell References: Relative and Absolute References

## 1. Meaning
A cell reference tells a formula which cell to use. Relative references change when copied; absolute references stay fixed.

## 2. Explanation
A2 is a relative reference. $A$2 is an absolute reference, with dollar signs locking both column and row. When a formula is copied down, relative references adjust automatically. Use F4 in supported desktop Excel versions to cycle reference styles.

## 3. Real-life example
A shop calculates tax on many product prices using one fixed tax-rate cell. The price reference should change for each row, but the tax-rate reference should remain fixed.

## 4. Learn by doing: mini-project
Enter product prices in B2:B6 and a tax rate in E1. In C2 enter =B2*$E$1 and copy down. Check that B2 changes to B3 while $E$1 remains fixed.

## 5. Practice task
Explain why the tax-rate reference must be absolute and identify which part of the formula should change when copied.

## 6. Device guide

**Works on: Both (Mobile and Laptop).** On mobile, type the dollar signs directly in the formula, for example =B2*$E$1, then copy the formula using the fill handle if available or copy and paste it. On a laptop, enter the formula and drag the fill handle down; F4 can help cycle reference types in desktop Excel. Google Sheets also supports $ absolute references.

## Key takeaway
You should be able to explain this topic in your own words and use it in a simple worksheet.

---

[Back to the Excel Learning Portfolio](../README.md) · [Basic Excel folder](./)
