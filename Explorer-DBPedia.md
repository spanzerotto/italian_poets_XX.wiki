## Liste Wikipedia des poètes italiens du XXème

[Poètes du XX]

Renvoi à la [page des listes]

[Poètes du XX]: https://it.wikipedia.org/wiki/Categoria:Poeti_italiani_del_XX_secolo

[page des listes]: https://github.com/spanzerotto/italian_poets_XX/wiki/Listes-po%C3%A8tes

## Liste DBPedia des poètes italiens



[Poètes italiens]

La liste inclu tous les poètes italiens, donc il est nécessaire une première requête SPARQL pour délimiter les dates de naissance au XXème siècle

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?targetPoet ?birthYear
WHERE {
?targetPoet <http://purl.org/dc/terms/subject>  dbr:Category:Italian_poets.
     ?targetPoet dbo:birthYear ?strYear .
     BIND(xsd:integer(str(?strYear)) AS ?birthYear)
FILTER ( (?birthYear >= 1900
              && ?birthYear < 1999) ) 
}
ORDER BY ?targetPoet

```
De cette recherche résultent peux de personnes. Essayons donc avec une autre liste

[Poètes italiens du XX]

```
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?subjects
WHERE {
?subjects  <http://purl.org/dc/terms/subject>  dbr:Category:20th-century_Italian_poets
}
```
Cette liste est surement plus ample de l'autre, même si pas complète: sont absents des poètes, mais probablement c'est du à un traitement et structuration des données encore plutôt primitives, comme l'écriture par string et sans renvoi aux links. Pour les autres requêtes je vais donc utiliser cette liste, qui avant je n'avais pas trouvée.

### SPARQL queries

#### Nombre des poètes dans la liste
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT (COUNT(*) as ?eff)
WHERE { 
?s dcterms:subject dbr:Category:20th-century_Italian_poets.
?s a dbo:Person.
  }
```

#### Parti politique

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT ?subjects ?party
WHERE {
?subjects  <http://purl.org/dc/terms/subject>  dbr:Category:20th-century_Italian_poets.
?subjects  dbo:party ?party
}
```

#### Lieu de naissance

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT ?subjects ?birthPlace
WHERE {
?subjects  dcterms:subject  dbr:Category:20th-century_Italian_poets.
?subjects  dbo:birthPlace ?birthPlace
}
```

#### Poètes antifascistes

```
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?subjects
WHERE {
?subjects  dcterms:subject  dbr:Category:20th-century_Italian_poets.
?subjects  dcterms:subject  dbr:Category:Italian_anti-fascists.
}
```
#### Poètes nés après 1900
```
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?subjects ?year
WHERE { ?subjects dcterms:subject dbr:Category:20th-century_Italian_poets .
     ?subjects dbo:birthYear ?birthYear .
     BIND(xsd:integer(str(?birthYear)) AS ?year)
FILTER ( (?year >= 1900
               ) ) }
ORDER BY ?year
```

[Poètes italiens]: https://dbpedia.org/page/Category:Italian_poets

[Poètes italiens du XX]: https://dbpedia.org/page/Category:20th-century_Italian_poets