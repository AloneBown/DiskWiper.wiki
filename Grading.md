<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Grading</h1>
<p>Every metric gets its own grade. The lowest grade wins and the limiting metric is reported as the reason.</p>
<h2>SSD / NVMe</h2>

Metric | A+ | A | B | C | D
-- | -- | -- | -- | -- | --
Life left, % | >=95 | 75-94 | 50-74 | 10-49 | <10
Power-on hours | <20000 | 20000 | 25000 | 35000 | 50000
Power cycles | <3000 | 3000 | 5000 | 10000 | 20000
Written, GB | <20000 | 20000 | 50000 | 100000 | 150000
Read, GB | <30000 | 30000 | 70000 | 120000 | 200000
Pending sectors | 0 | - | - | 1-9 | >=10
Reallocated sectors | 0 | - | - | 1-9 | >=10


<h2>SSD life attribute</h2>
<p>Source priority: NVMe <code>PercentageUsed</code> (100 - used), then the vendor attribute from <code>smart_db.json</code>, then a name match. Attributes named "used" are inverted, values outside 0-100 and non-life attributes are ignored, several candidates give the lowest value. If nothing is found the life is shown as <code>?</code> and the class cannot be better than A.</p></body></html><!--EndFragment-->
</body>
</html>