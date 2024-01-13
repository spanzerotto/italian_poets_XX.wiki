# Commentaire au Modèle conceptuel (MCD)

Le modèle conceptuel crée avec drawio (trouvable sur la page [code] du repository) est constitué d'un total de 15 classes d'objet, dont 6 Persistent items, 7 Temporal entities et 1 Cateogory relationship. Le commentaire au modèle conceptuel sera effectué en anglais, de façon telle de mieux suivre la terminologie appliée. 

[code]: https://github.com/spanzerotto/italian_poets_XX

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

## Organisation

### Type

Persistent item

### Description

Organization that regroups humans for a specific reason (declared in the property "type").

### Properties

Name, acronym, type (party, university, editor), foundation date.

## Studies

### Type

Temporal entity

### Description

The studies undertaken by the person. Relates the person to the institution of studies (class "Organisation"), expressing the period and the subject of the studies.

### Properties

Faculty, begin date, end date (period of studies).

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

A literary product of the human intellect that has been publied. 

### Properties

Title, type of literary work (form -poem, prose, or a mix of the two- and eventually category -novel, essay, epistles, ...-), date of publication.

## Implication

### Type

Category relationship

### Description

Relates the person to the bibliographic object. A person can be implied in a literary work in many ways: being the author (or co-author), the critic, the author of the preface, the publisher, ...

### Property

Type of relationship.

## Periodical

### Type

Persistent item

### Description

A periodic paper that is specialized in some sectors or aspects of the world: current affairs or themes of all kinds (arts, science, kitchen, medicine, beauty, gossip, politics, engines, ...). It has a physical base in its headquarters, and -especially in the cases here analyzed- is often linked to another enthity (mainly political). 

### Properties

Name, type (which type of paper is it -review, journal, newspaper-), description (what is its theme or subject), foundation date, stop publication date.

## Location

### Type

Temporal entity

### Description

The headquarter of a periodical is based in a specific geographical place. However, it is not stationary for all the time of existence of the periodical: there are cases where a periodical changes place of its headquarter.

### Properties

Begin date, end date.

## Contribution

### Type

Temporal entity

### Description

Express the contribution that a person brings to a newspaper, usually via the writing of articles or commentary (but can also be a financiar contribution or an engagement in the editorial staff).

### Properties

Begin date, end date.

## Alignement

### Type

Temporal entity

### Description

The positioning of the party in the political spectre, following the categories of left, centre and right.

### Properties

Description, begin date, end date.

## Reference

### Type

Temporal entity

### Description

Expresses the relationship between periodical and organisation (party). A paper can be linked in many ways (see the examples of the property "notes") to one party in a specific period of time.

### Properties

Begin date, end date, notes (type of relationship: official organ, same position but different entities, ...)

## Membership

### Type

Temporal entity

### Description

Express the relation between person and organisation (party), so the period of time a person militates in (or is linked with) a party.

### Properties

Begin date, end date.
