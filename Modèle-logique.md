person(pk_person, name, definition, gender, fk_birth, death_date)

appellation(pk_appellation, fk_person, name, definition)

birth(pk_birth, date, fk_geographical_place)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, region)

geographical_place_type(pk_geographical_place_type, name, definition)

institution(pk_institution, name, definition, fk_geographical_place, foundation_date)

pursuit(pk_pursuit, begin_date, end_date, fk_person, fk_institution)

book(pk_book, title, type, fk_person, fk_publication, fk_editor)

publication(pk_publication, date)

editor(pk_editor, name,foundation_date, fk_geographical_place)

newspaper(pk_newspaper, name, fk_geographical_place, description, foundation_date, stop_publication_date)

party(pk_party, name, alignment, acronym, foundation_date)

appartenence(pk_appartenence, begin_date, end_date, fk_party, fk_newspaper, fk_person)

contribution(pk_contribution, begin_date, end_date, quantity, fk_person, fk_newspaper)