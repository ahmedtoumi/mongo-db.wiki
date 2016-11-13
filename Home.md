# Mongo DB

All those examples are inspired from mongo db univversity courses

## Aggregation

### Simple Examples

We will use the [products](https://github.com/ahmedtoumi/mongo-db/blob/master/products__m101p.js) collection as an example
To start we would like to translate this SQL request to mongo db :

`select manufacturer, count(*) from products group by manufacturer`

the result will be :
`db.products.aggregate([` <br />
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

`db.products.aggregate([` <br />
    `{$group:` <br />
     `{` <br />
	 `_id:"$category", ` <br />
	 `num_products:{$sum:1}` <br />
     `}` <br />
    `}`<br />
`])` <br />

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
