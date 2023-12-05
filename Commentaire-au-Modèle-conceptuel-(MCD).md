# Commentaire au Modèle conceptuel (MCD)

## Person

### Type

Persistent item

### Description

Human being.

### Properties

Name, definition (based on the wikipedia page, express the major activities and works undertaken), gender, death date.

## Appellation

### Type

Persistent item

### Description

Name that identifies the person. Not everytime -and those are the cases for which is interesting to have this class- correspond to the registry name.

### Properties

Name, definition (explication or motivation)

## Institution

### Type

Persistent item

### Description

Institution of studies

### Properties

Name, definition (what kind of school is it? University, professional school, ...), foundation date.

## Pursuit

### Type

Temporal entity

### Description

The studies undertaken by the person. Relates the person to the institution of studies, expressing the period and the subject of the studies.

### Properties

Begin date, end date (period of studies), faculty.

## Geographical place

### Type

Persistent item

### Description

A geographical place on the earth, a physical place which can be found on globes and charts.

### Properties

Name, longitude, latitude, region (which region of its State it belongs).

## Geographical place type

### Type

Persistent item

### Description

Express the typology of the place, depending on its size and population. For example, a place can be a small village, a municipality or a big metropolitan city. Is related -since it specifies- to a geographical place.

### Properties

Name, definition.

## Birth

### Type

Temporal entity

### Description

Date of birth of the person. Relates the person to the place of birth.

### Property

Date

## Bibliographic object

### Type

Persistent item

### Description

A literary product of the human intellect that has been publied in one -or more- edition-s. 

### Properties

Title, type of literary work (form -poem, prose, or a mix of the two- and eventually category -novel, essay, epistles, ...-), date of publication.

## Implication

category relationship

### Type

### Description

Relates the person to the bibliographic object. A person can be implied in a literary work in many ways: being the author (or co-author), the critic, the author of the preface, the publisher, ...

### Property

Type of relationship.

## Editor

### Type

Persistent item

### Description

A publishing house that publishies a literary work. However, the editor can also be just a single person that doesn't have (maybe yet) his own enterprise, but just a studio. Not everytime a bibiographic object has an editor: works can also be self-publishied (is the case of the book of poems *Cuore* by Leonardo Sinisgalli)

### Properties

Name, foundation date. Plus, is related to the geographical place, that express the place of his headquarter.

## Newspaper

### Type

Persistent item

### Description

A periodic paper that is specialized in some sectors or aspects of the world: current affairs or themes of all kinds (arts, science, kitchen, medicine, beauty, gossip, politics, engines, ...). It has a physical base in its headquarters, and -especially in the cases here analyzed- is often linked to another enthity (mainly political). 

### Properties

Name, description (which type of paper is it -review, journal, newspaper- and what is its theme), foundation date, stop publication date.

## Location

### Type

Temporal entity

### Description

The headquarter of a newspaper is based in a specific geographical place. However, it is not stationary for all the time of existence of the newspaper: there are cases where a newspaper changes place of its headquarter.

### Properties

Begin date, end date.

## Contribution

### Type

Temporal entity

### Description

Express the contribution that a person brings to a newspaper, usually via the writing of articles or commentary (but can also be a financiar contribution or an engagement in the editorial staff).

### Properties

Begin date, end date.

## Party

### Type

Persistent item

### Description

A political entity that pursuit the objectif of managing the political power in a territory.

### Properties

Name, alignement (positioning in the political spectre following the categories of left, centre and right), acrnoym, foundation date. 

## Reference

### Type

Temporal entity

### Description

Express the relationship between newspaper and party. A newspaper can be linked in many ways to one party in a specific period of time.

### Properties

Begin date, end date, notes (type of relationship: official organ, same position but different entities, ...)

## Membership

### Type

Temporal entity

### Description

Express the relation between person and party, so the period of time a person militates in (or is linked with) a party.

### Properties

Begin date, end date.
