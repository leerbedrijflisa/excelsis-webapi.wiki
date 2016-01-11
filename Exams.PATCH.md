Exams PATCH
=================

`PATCH /exams/{id}`

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`id`				| The Id of the exam.

#####Field

Parameter 			| Description
--------------------|------------
`category_id`		| The Id of the category that belongs to the exam.


Request
-------

Action		| Field   										| Allowed values
------------|-----------------------------------------------|---------------
`Add`		|`categories/{category_id}/criteria` 			| object
			|`value/order` 									| number
            |`value/weight` 								|`fail`, `pass` or `excellent`
            |`value/title` 									| text
            |`value/description` 							| text
            |												|
`Add`		|`categories` 									| object
			|`value/order` 									| number
            |`value/name` 									| text
            |												|
`replace`	|`status`										| string
			|`value`										|`draft` or `published`

###Example

```JSON
[
    {
        "action": "add",
        "field": "categories/1/criteria",
        "value": {
            "order": 1,
            "title": "some title",
            "description": "some description",
            "weight": "fail"
        }
    }
]
```

Availability
------------

**Version**

1.0.0-alpha-4 or higher