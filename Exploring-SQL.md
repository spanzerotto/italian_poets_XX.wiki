# SQL's queries

Here some of the queries that I've done on DBeaver. I started doing some practice with baisc queries, and then they get a bit more complicated.

I will report them with copy/paste, not knowing if there is a possibility to push the SQL Script directly here in a GitHub page.

## 1

SELECT name , description 

FROM newspaper n

WHERE foundation_date > 1900

AND description LIKE '%political%'


With this first query I can see which are the political magazines founded after 1900.

## 2

SELECT name , acronym  

FROM party p  

WHERE alignement != 'centre-left'


This query shows the parties that are not aligned in the "centre-left" category.

## 3 

SELECT name 

FROM newspaper n 

WHERE name LIKE '%Italia%'


This query list the newspaper which name includes the word "Italia".

## 4

SELECT pk_person , Faculty , begin_date , end_date , pk_institution

FROM pursuit p2  join person p on pk_person = fk_person JOIN institution i on pk_institution = fk_institution 


This query shows the details of the school formation of which author: it illustrates (beyond person and institution concerned) the faculty and the dates of the studies. 

## 5

SELECT pk_person , pk_newspaper , description , p.name , n.name

FROM contribution c join person p on pk_person = fk_person JOIN newspaper n on pk_newspaper = fk_newspaper 

WHERE description LIKE '%political%' OR '%literary%'


This query illustrate which person contribued to a newspaper of political or literary type.

# SQL's views

