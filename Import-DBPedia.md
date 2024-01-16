## Import dans le database

Dans cette partie, le travail ce effectuera dans un autre database, "poets_import.db", qui se trouve dans la page [code] de ce repository.

[code]: https://github.com/spanzerotto/italian_poets_XX

### Personnes
Après avoir vidé la liste "person" dans ce nouveau database, l'étape suivante a été celle de trouver, avec une requête SPARQL, la liste DBPedia des poètes et la enregistrer dans le format CSV.

```
    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbp: <http://dbpedia.org/property/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    SELECT DISTINCT ?s  (str(?label) as ?name) ?birthYear
    WHERE {
    SELECT DISTINCT ?s ?birthDate ?birthYear ?label
    WHERE { 
        {?s dcterms:subject dbr:Category:20th-century_Italian_poets. }
        ?s a dbo:Person;
        dbp:birthDate | dbo:birthDate ?birthDate;
        rdfs:label ?label.
        BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
 }
```
À partir de ce document CSV il a été crée une table (nommée "Liste_poètes") dans le database poets_import.db. 

Après avoir verifié (et supprimé) les doublons, trouvable avec la requête

```
SELECT s
FROM Liste_poètes lp  
GROUP BY s 
HAVING COUNT(*) > 1 
```
c'était enfin possible de remplir la liste "person" avec les données trouvées précédemment. Ensuite la table "uri_reference" a été crée et remplie, de façon telle qu'elle contient l'association entre chaque personne et son exact URI de référence.
```    
INSERT INTO person (name, _original_uri_)
SELECT name, s
FROM Liste_poètes 
    
INSERT INTO uri_reference (fk_person , exact_reference , fk_document )
SELECT pk_person, _original_uri_ , 1
FROM person p
```
### Occupation

La première étape pour individuer les occupations des personnes listés a été une requête SPARQL, dès laquelle la table "dbp_occupation" a été crée.
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?s AS ?subject_uri) (dbo:occupation as ?property_uri) (?target AS ?object_uri)  (?name as ?label)
#(COUNT(*) AS ?effectif) 
WHERE {
SELECT DISTINCT ?s ?target (str(?label) as ?name)
WHERE { 
        {?s dcterms:subject dbr:Category:20th-century_Italian_poets. }
        ?s a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
    dbp:occupation | dbo:occupation ?target.
?target rdfs:label ?label.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER (  LANG(?label) = 'en') 
        }
ORDER BY ?birthYear
}
```
La table résultante a puis été inspectée.

```    
SELECT subject_uri 
FROM dbp_occupation do 
GROUP BY subject_uri  
HAVING COUNT(*) > 1
```
Ensuite les données ont été insérée dans la nouvelle table "occupation".
```
INSERT INTO occupation (label, original_uri) 
SELECT  label , subject_uri
FROM dbp_occupation 


INSERT INTO occupation (original_uri, label)
SELECT object_uri, label
FROM dbp_occupation  
GROUP BY object_uri, label 
ORDER BY label


SELECT p.name , o.label 
FROM dbp_occupation do 
JOIN person p ON p._original_uri_ = do.subject_uri  
JOIN occupation o ON o.original_uri = do.object_uri 

```
Enfin, la création d'une table pursuit a permis de faire l'association entre personnes et occupation.
```
INSERT INTO pursuit (fk_person, fk_occupation )
SELECT p.pk_person, o.pk_occupation 
FROM dbp_occupation do 
JOIN person p ON p._original_uri_ = do.subject_uri  
JOIN occupation o ON o.original_uri = do.object_uri 
```

## Analyse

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

## Export et graphique

Une fois exportée cette requête en CSV c'est possible, en travaillant avec un logiciel tableur comme Excel, de créer un graphique.
Le graphique qui illustre le nombre de personnes nées par période se trouve [ici], avec le nom "period_graph.xlxs".

[ici]: https://github.com/spanzerotto/italian_poets_XX