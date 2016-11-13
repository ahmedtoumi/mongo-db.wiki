# Mongo DB

All those examples are inspired from mongo db univversity courses

## Aggregation

### Simple Examples

We will use the [products](https://github.com/ahmedtoumi/mongo-db/blob/master/products.js) collection as an example
NB: to import data in mongodb use this command line <br />
`> mongoimport --db dbName --collection collectionName fileName.json`

To start we would like to translate this SQL request to mongo db :

`select manufacturer, count(*) from products group by manufacturer`

the result will be :
`> db.products.aggregate([` <br />
    `{$group:` <br />
     `{` <br />
	 `_id:"$manufacturer", ` <br />
	 `num_products:{$sum:1}` <br />
     `}` <br />
    `}`<br />
`])` <br />

A second example :

`select category, count(*) from products group by category`

the result will be :

`> db.products.aggregate([` <br />
    `{$group:` <br />
     `{` <br />
	 `_id:"$category", ` <br />
	 `num_products:{$sum:1}` <br />
     `}` <br />
    `}`<br />
`])` <br />

To Execute an aggregation query, mongo-db run through the collections that exist prior to stage of pipeline ($group) and then building a new set of documents with the _id as specified (manufacturer or category in the previous example) and then run the aggregation operator on the other fieldthat we have created (num_products in this example).

### Aggregation Pipeline
the following are the stages in the aggregation pipeline

1. $project -> reshape -> 1:1
2. $match -> filter -> n:1
3. $group -> aggregate -> n:1
4. $sort -> sort -> 1:1
5. $skip -> skips -> n:1
6. $limit -> limits -> n:1
7. $unwind -> normalize -> 1:n
8. $out -> output -> 1:1
9. $redact : security operator
10. $geonear : to perform location queries

### Aggregation expressions

1. $sum : 
When would like to calculate a population of a state if we know already the population on cities <br />

`$> mongoimport --db agg --collection zips` [zips.json](https://github.com/ahmedtoumi/mongo-db/blob/master/zips.json) <br />
`> db.zips.aggregate([ {$group: {_id:"$state", population:{$sum:"$pop"} } }])`

2. $avg
This query is to calculate the population average by state <br />
`> db.zips.aggregate([{$group:{"_id":"$state" ,"average_pop":{$avg:"$pop"}}}])` <br />

3. $addToSet
The goal of this query is to collect postal codes for each city <br />
`> db.zips.aggregate([{$group: {  _id: "$state" , "postal_codes":{$addToSet:"$_id"}}}])`

4. $push
The $push expression is similar as tha the $addToSet one but there is a small difference that the push don't check if there is already the same value on the created list (duplicated value is possible) <br />
`> db.zips.aggregate([{$group: {  _id: "$state" , "postal_codes":{$push:"$_id"}}}])`

5. $min and $max
Those expressions allow to lookup for a minimum or a maximum on a field, but it's not clear enough as a document on result. <br />
`> db.zips.aggregate([{$group: {  _id: "$state" , "pop":{$max:"$pop"}}}])`

 $first, $last.

### Aggregation with compound grouping

Now we would like to translate a more complicated query that combine more than one keys for grouping.

_**SQL Query :**_ <br />
`select manufacturer, category, count(*) from products group by manufacturer, category`

_**Mongo Query:**_ <br />
`> db.products.aggregate([` <br />
    `{$group:` <br />
     `{` <br />
	 `_id: {` <br />
	     `"manufacturer":"$manufacturer", ` <br />
	     `"category" : "$category"},` <br />
	 `num_products:{$sum:1}` <br />
     `}` <br />
    `}` <br />
`])` <br />

**We have to explain that mongo db accept an object (json) in the _id field and that what we use to execute an aggregation we multiple key.**