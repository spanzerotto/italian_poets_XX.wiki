person(pk_person, name, definition, gender, fk_birth, death_date)

appellation(pk_appellation, fk_person, name, definition)

birth(pk_birth, date, fk_geographical_place)

geographical_place(pk_geographical_place, name, longitude, latitude, region, fk_geographical_place_type)

geographical_place_type(pk_geographical_place_type, name, definition)

organisation(pk_organisation, name, acronym, type, foundation_date, fk_geographical_place)

studies(pk_studies, begin_date, end_date, faculty, fk_person, fk_organisation)

bibliographic_object(pk_bibliographic_object, title, type, date_of_publication, fk_organisation)

implication(pk_implication, type of relationship, fk_person, fk_bibliographic_object)

periodical(pk_periodical, name, type, description, foundation_date, stop_publication_date)

reference(pk_reference, begin_date, end_date, notes, fk_periodical, fk_organisation)

location(pk_location, begin_date, end_date, fk_periodical, fk_geographical_place)

membership(pk_membership, begin_date, end_date, fk_organisation, fk_person)

alignement(pk_alignement, descritpion, begin_date, end_date, fk_organisation)

contribution(pk_contribution, begin_date, end_date, fk_person, fk_periodical)