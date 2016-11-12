# Mongo DB

All those examples are inspired from mongo db univversity courses

## Aggregation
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

