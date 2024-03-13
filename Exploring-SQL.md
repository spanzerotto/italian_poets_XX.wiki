# SQL's queries

Here are some of the queries I did using DBeaver.


## Political periodical founded after 1900

```
SELECT name , description 
FROM periodical p 
WHERE foundation_date > 1900
AND description LIKE '%political%'

```

With this first query I can see which are the political magazines founded after 1900.

## Number of membership to a political party

```
SELECT COUNT(fk_person) 
FROM membership m join organisation o on fk_organisation = pk_organisation
WHERE o."type" = "party"
```
This query finds the number of membership (not of people!) to a party. To find out the number of people (couting the same value "person" as one) we should add the function ``` DISTINCT``` in the parenthesis before ``` fk_person```.

## Book without editor

```
SELECT title 
FROM bibliographic_object bo 
WHERE fk_organisation ISNULL 
```
From this query results all the bibliographic objects that weren't published by an editor. This means probably that they were self-published by the author itself, however it is also possible that the editor isn't indicated, so the information is "only" missing.

## Studies

```
SELECT p.name AS person_name, o.name AS organisation_name, Faculty , begin_date , end_date
FROM studies s  join person p on pk_person = fk_person JOIN organisation o  on pk_organisation  = fk_organisation
WHERE o."type" = 'university' 
````

This query shows the details of the school formation of which author: it illustrates (beyond person and institution concerned) the faculty and the dates of the studies. 

## People writing on literary or political periodical

```
SELECT p2.name AS periodical_name, description , p.name AS person_name, begin_date , end_date 
FROM contribution c join person p on pk_person = fk_person JOIN periodical p2  on pk_periodical = fk_periodical 
WHERE description LIKE '%political%' OR '%literary%'
```

This query illustrate which person contribued to a newspaper of political or literary type.

## People in a left party
```
SELECT p.name AS person_name, o.name AS organisation_name, m.begin_date, m.end_date 
FROM membership m join person p on fk_person = pk_person
JOIN organisation o on m.fk_organisation = pk_organisation
JOIN alignement a on a.fk_organisation = pk_organisation
where o."type" = 'party' and a.description = 'left' 
```
With this query is possible to see which person were member of a political party left-aligned.

# SQL's views

Transformation of some queries in views

## Contributions on political or literary magazine
```
CREATE VIEW [contributions_on_political_or_literary_magazine] AS 
SELECT p2.name AS periodical_name , description , p.name AS person_name , begin_date , end_date 
FROM contribution c join person p on pk_person = fk_person JOIN periodical p2  on pk_periodical = fk_periodical 
WHERE description LIKE '%political%' OR '%literary%'
```
## People in left aligned parties
```
CREATE VIEW [people_in_left_aligned_parties] as
SELECT p.name AS person_name, o.name AS organisation_name, m.begin_date, m.end_date 
FROM membership m join person p on fk_person = pk_person
JOIN organisation o on m.fk_organisation = pk_organisation
JOIN alignement a on a.fk_organisation = pk_organisation
where o."type" = 'party' and a.description = 'left'
```

## Superior education
```
CREATE VIEW [superior_education] AS
SELECT p.name AS person_name , Faculty , begin_date , end_date , o.name AS organisation_name
FROM studies s  join person p on pk_person = fk_person JOIN organisation o  on pk_organisation  = fk_organisation
WHERE o."type" = 'university';
```

Two CSV files exported from a query and a view from the SQL database can be found on the [code page].

[code page]: https://github.com/spanzerotto/italian_poets_XX