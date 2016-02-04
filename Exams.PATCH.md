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
`Add`		|`categories/{category_id}/criteria` 				| `value` = `object`
			|			 										| `value/order` = `number`
            |													| `value/title` = `all characters`
            |													| `value/description` = `all characters`
            |													| `value/weight` = `fail`, `pass` or `excellent`
            |`categories`										| `value` = object`
            |													| `value/order` = `number`
            |													| `value/name` = `all characters`
            |													|
`move`		|`categories/{category_id}/criteria/{criterion_id}` | `target` = `categories/{category_id}`
			|													|
`replace`	|`status`											| `value` = `draft`, `inactive` or `published`
			|													|
`remove`	|`categories`										| `value` = `number` Note: you can only remove a categorie if it has no children (criteria).
			|`categories/{category_id}/criteria`				| `value` = `number`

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

1.0.0-alpha-5 or higher
