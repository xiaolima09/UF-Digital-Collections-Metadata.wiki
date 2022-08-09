ufdcstaff, a PostgreSQL database has been retired in 2021 and here below lists the common queries used. 

# Common Queries in ufdcstaff
(accessed via DBeaver)

### All Genre Terms and their counts across UFDC, higher count first
`select count(genre) as count, mg.text  from metsy_genre mg group by mg.text order by count desc`

### Find all records/items where Genre is “Corporation reports”
`SELECT * FROM metsy_genre mg WHERE "text" = 'Corporation reports'`

### Find all records/items where Genre holds “art”
``SELECT * FROM metsy_genre mg WHERE "text" like 'art%'``

### All Rights Statement and their counts across UFDC, lower Count first
`select count(item_rights) as count, mg.text  from metsy_item_rights mg group by mg.text order by count asc` 

### All Topic Subjects of An Aggregation, order by BibID
`SELECT msa .item, ms.text,msa.text FROM metsy_smd_agg msa, metsy_subtopic ms WHERE msa.item=ms.item and msa.text = 'HNCCOLL'order by item asc`

### Return Bibid, Genre from Genre Table Where Genre are from a list of values
`SELECT item,text `
`FROM metsy_genre mg `
`WHERE text IN ('newspaper','clippings','book')`

# Notes
Escaping single quotes ' by doubling them up -> '' is the standard way

For instance
`SELECT * FROM metsy_genre mg WHERE "text" = 'Children''s literature'` 


