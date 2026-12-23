Grading
 · MD
# Grading
 
Every metric gets its own grade. The lowest grade wins and the limiting metric is reported as the reason.
 
## SSD / NVMe
 
| Metric | A+ | A | B | C | D |
|---|---|---|---|---|---|
| Life left, % | >=95 | 75-94 | 50-74 | 10-49 | <10 |
| Power-on hours | <20000 | 20000 | 25000 | 35000 | 50000 |
| Power cycles | <3000 | 3000 | 5000 | 10000 | 20000 |
| Written, GB | <20000 | 20000 | 50000 | 100000 | 150000 |
| Read, GB | <30000 | 30000 | 70000 | 120000 | 200000 |
| Pending sectors | 0 | - | - | 1-9 | >=10 |
| Reallocated sectors | 0 | - | - | 1-9 | >=10 |
 
For hours, cycles, written and read the column value is the lower bound of that grade.
 
## HDD
 
| Metric | A+ | A | B | C | D |
|---|---|---|---|---|---|
| Power-on hours | <20000 | 20000 | 40000 | 60000 | - |
| Reallocated sectors | 0 | 1-19 | 20-199 | 200-1999 | >=2000 |
| Pending sectors | 0 | - | - | 1-9 | >=10 |
 
## SSD life attribute
 
Source priority: NVMe `PercentageUsed` (100 - used), then the vendor attribute from `smart_db.json`, then a name match. Attributes named "used" are inverted, values outside 0-100 and non-life attributes are ignored, several candidates give the lowest value. If nothing is found the life is shown as `?` and the class cannot be better than A.