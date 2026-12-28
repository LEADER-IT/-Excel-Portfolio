# Intermediate Excel — Day 2

## Topic
AND and OR with IF

## 1. Meaning
AND is TRUE only when every test is true; OR is TRUE when at least one test is true. They can be combined with IF.

## 2. Explanation
Example: =IF(AND(B2>=35,C2>=35),"Pass","Review") requires both subject marks to pass. =IF(OR(B2="Urgent",C2>1000),"Check","Normal") triggers if either condition is met.

## 3. Real-life example
A college may mark an applicant eligible only if both attendance and marks meet minimum requirements.

## 4. Learn by doing: mini-project
Create columns for attendance and marks. Use IF with AND to return Eligible only when both conditions meet your chosen thresholds. Add a second formula using OR for a warning if either value is below target.

## 5. Practice task
Write one example where AND is suitable and one where OR is suitable.

## 6. Device guide

**Works on: Both (Mobile and Laptop).** Enter AND or OR inside an IF formula on either device. On mobile, type the formula carefully and review the result; on a laptop, copy the formula down using the fill handle. Both Excel and Google Sheets support these logical functions.

## Key takeaway
Understand the idea, practise it in Excel, and check your result with sample data.

---
[Back to the Excel Learning Portfolio](../README.md)
