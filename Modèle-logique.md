person(pk_person, name, definition, gender, fk_birth, death_date)

appellation(pk_appellation, fk_person, name, definition)

birth(pk_birth, date, fk_geographical_place)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, region, fk_geographical_place_type)

geographical_place_type(pk_geographical_place_type, name, definition)

institution(pk_institution, name, definition, fk_geographical_place, foundation_date)

pursuit(pk_pursuit, begin_date, end_date, faculty, fk_person, fk_institution)

bibliographic_object(pk_bibliographic_object, title, type, date_of_publication, fk_implication, fk_editor)

implication(pk_implication, type of relationship, fk_person, fk_bibliographic_object)

editor(pk_editor, name, foundation_date, fk_geographical_place)

newspaper(pk_newspaper, name, description, foundation_date, stop_publication_date)

reference(pk_reference, begin_date, end_date, notes, fk_newspaper, fk_party)

location(pk_location, begin_date, end_date, fk_newspaper, fk_geographical_place)

party(pk_party, name, alignment, acronym, foundation_date)

membership(pk_membership, begin_date, end_date, fk_party, fk_person)

contribution(pk_contribution, begin_date, end_date, fk_person, fk_newspaper)