# Advanced Excel — Day 2

## Topic
Dynamic Array Functions: FILTER, SORT, SORTBY, UNIQUE and SEQUENCE

## 1. Meaning
Dynamic-array functions return a set of results that can spill into neighbouring cells automatically.

## 2. Explanation
FILTER returns rows meeting criteria; SORT sorts an array; SORTBY sorts by another range; UNIQUE removes duplicates; SEQUENCE generates a number sequence. Example: =FILTER(A2:C20,C2:C20="Mumbai","No matches"). Ensure the spill area is empty.

## 3. Real-life example
A recruiter can display only candidates from one city, or create a unique list of departments from a staff dataset.

## 4. Learn by doing: mini-project
Create a candidate list. Use FILTER to show one city, SORTBY to order by score, UNIQUE to list cities once, and SEQUENCE to generate serial numbers.

## 5. Practice task
What happens if a cell blocks the spill range? Clear the blocking cell and observe the result.

## 6. Device guide

**Works on: Both (Mobile and Laptop), with Laptop recommended.** Dynamic-array formulas can be entered on mobile, but reviewing spilled results and larger ranges is easier on a laptop. FILTER, SORT, SORTBY, UNIQUE, and SEQUENCE are supported in modern Excel; Google Sheets has equivalent functions, though names or behaviour can differ. Older Excel versions may not support all of them.

## Key takeaway
Understand the idea, practise it in Excel, and check your result with sample data.

---
[Back to the Excel Learning Portfolio](../README.md)
