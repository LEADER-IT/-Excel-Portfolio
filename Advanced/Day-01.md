# Advanced Excel — Day 1

## Topic
Lookup Functions: XLOOKUP, HLOOKUP, XMATCH and INDEX + MATCH

## 1. Meaning
Lookup functions find a value in a dataset and return related information; XMATCH returns a position that can be used by another function.

## 2. Explanation
XLOOKUP searches a lookup array and returns a corresponding result. HLOOKUP searches across the first row of a table. XMATCH returns a matching position. INDEX returns a value at a position, and MATCH finds a position. Example: =XLOOKUP(E2,A2:A20,C2:C20,"Not found"). Availability depends on Excel version.

## 3. Real-life example
A shop enters a product ID and retrieves the product name or price from its catalogue.

## 4. Learn by doing: mini-project
Create a product catalogue with ID, Name, and Price. Use XLOOKUP to return the name and price for an ID entered in a separate input cell. If XLOOKUP is unavailable, practise INDEX and MATCH.

## 5. Practice task
Test an existing ID and a missing ID. Explain how the not-found result helps the user.

## 6. Device guide

**Works on: Both (Mobile and Laptop), but Laptop recommended.** Lookup formulas can be typed on mobile, but comparing ranges and fixing references is easier on a laptop. XLOOKUP and XMATCH require a supported Excel version; Google Sheets has XLOOKUP in supported accounts and also offers INDEX/MATCH. HLOOKUP and INDEX/MATCH are widely supported. Check function availability in your app.

## Key takeaway
Understand the idea, practise it in Excel, and check your result with sample data.

---
[Back to the Excel Learning Portfolio](../README.md)
