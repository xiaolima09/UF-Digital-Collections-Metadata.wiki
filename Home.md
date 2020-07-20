Welcome to the UFDC-Metadata-Improvement wiki!

# Common Queries in ufdcstaff
(accessed via DBeaver)

### All Genre Terms and their counts across UFDC, higher count first

`select count(genre) as count, mg.text  from metsy_genre mg group by mg.text order by count desc`

### Find all records/items where Genre is “Corporation reports”

`SELECT * FROM metsy_genre mg WHERE "text" = 'Corporation reports'`

### All Rights Statement and their counts across UFDC, lower Count first
`select count(item_rights) as count, mg.text  from metsy_item_rights mg group by mg.text order by count asc 
`

# Notes
Escaping single quotes ' by doubling them up -> '' is the standard way

For instance
`SELECT * FROM metsy_genre mg WHERE "text" = 'Children''s literature'` 


