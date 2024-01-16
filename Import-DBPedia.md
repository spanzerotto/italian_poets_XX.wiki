## Import

### Génération

```
WITH RECURSIVE
cnt(x) AS (
SELECT 1811
UNION ALL
SELECT x+20 FROM cnt
WHERE x < 1953
), tw1 AS (
SELECT x as begin_a, x+29 as end_a FROM cnt
)
UPDATE Liste_poètes  SET period = begin_a
FROM tw1
WHERE birthYear BETWEEN tw1.begin_a AND tw1.end_a;
```
Les personnes sont groupées selon leur dates de naissance dans périodes de 20 ans. J'ai opté pour 20 ans plutôt que 50 car la période totale prise en considération est seulement d'un siècle.