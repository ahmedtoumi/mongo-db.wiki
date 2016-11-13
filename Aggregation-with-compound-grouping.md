Now we would like to translate a more complicated query that combine more than one keys for grouping.

_**SQL Query :**_ <br />
`select manufacturer, category, count(*) from products group by manufacturer, category`

_**Mongo Query:**_ <br />
``