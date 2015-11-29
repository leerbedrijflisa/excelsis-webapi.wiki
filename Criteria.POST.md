Criteria POST
=============

`POST /criteria/{exam_id}`

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`{exam_id}`			| The Id of the exam.

Request
-------

Field     		| Description								 |???	  |	Allowed values
----------------|--------------------------------------------|--------|----------------------
`order`   		| The way the criterion are ordered.		 |Required|	number
`title`   		| The title of the criterion.				 |Required|	text
`description`   | The description of the criterion.		 	 |Required|	text
`categoryId`	| The category where the criterion belongs to|Required| number
`value`   		| The value that the student is assessed on. |Required| Fail, Pass, Excellent

###Example

```JSON
{
   "order": 1,
   "title": "De student laat zien dat hij zich goed heeft voorbereid",
   "description": "De examen kandidaat leest niet voor.",
   "categoryId": 1,
   "value": "voldoende"
}
```

Availability
------------

**Version**

1.0.0-alpha-1 or higher