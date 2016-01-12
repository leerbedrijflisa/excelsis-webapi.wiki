Exams PATCH
=================

`PATCH /exams/{id}`

For common rules about the URI please check the common section on the home page.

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

Action		| Field   											| Allowed values
------------|---------------------------------------------------|---------------
Add`		|`categories/{category_id}/criteria` 				| `value` = `object`
			|`value/order` 										| `value` = `number`
            |`value/weight` 									| `value` = `fail`, `pass` or `excellent`
            |`value/title` 										| `value` = `text`
            |`value/description` 								| `value` = `text`
            |													|
`Add`		|`categories` 										| `value` = `object`
			|`value/order` 										| `value` = `number`
            |`value/name` 										| `value` = `text`
            |													|
`move`		|`categories/{category_id}/criteria/{criterion_id}` | `target` = `ategories/{category_id}` 
			|													|
`replace`	|`status`											| string
			|`value`											|`draft` or `published`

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
