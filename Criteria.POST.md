Criteria POST
=============

`POST /criteria/{id}`

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`{id}`			| The Id of the exam.

Request
-------

Field     		| Description								 |???	  |	Allowed values
----------------|--------------------------------------------|--------|----------------------
`order`   		| The way the criterion are ordered.		 |Required|	number
`title`   		| The title of the criterion.				 |Required|	text
`description`   | The description of the criterion.		 	 |Required|	text
`categoryId`	| The category where the criterion belongs to|Required| number
`weight`   		| The value that the student is assessed on. |Required| `fail`, `pass`, `excellent`

###Example

```JSON
{
   "order": 1,
   "title": "De student laat zien dat hij zich goed heeft voorbereid",
   "description": "De examen kandidaat leest niet voor.",
   "categoryId": 1,
   "weight": "pass"
}
```

Availability
------------

**Version**

1.0.0-alpha-1 or higher