Exams GET single
================

`GET /exams/{subject}/{cohort}/{name}/`

Parameters
----------

#####Path

Parameter   | Description
------------|------------
`subject`	| The name of the subject of the exam.
`cohort`	| The year the student taking the exam started there course of the exam.
`name`		| The name of the exam.

Note: if the `name` contains spaces in the url you must replace them with dashes (`-`).
Example if you want to request "realiseren van een applicatie" it will look like `/realiseren-van-een-applicatie` not like `/realiseren%20van%20een%20applicatie` or `realiseren van een applicatie`. 
Preferably use lowercase characters in the url, uppercase characters will not break the application but please do not use them.

Response
--------

Field     							| Description
------------------------------------|-----------------------------------------------------------
`id`								| The id of the exam.
`name`								| The name of the exam.
`cohort`							| The year the student taking the exam started there course.
`crebo`								| The number of the course the student is part of.
`subject`							| The name of the subject.
`status`							| The status of the exam. This can be 'published' or 'draft'.
`categories`						| A list of categories that belongs to the exam.
`categories.order`					| The way the categories are ordered.
`categories.name`					| The name of the category that is shown on the exam.
`categories.criteria`				| A list of criteria that belongs to the category.
`categories.criteria.order`			| The way the criterion are ordered.
`categories.criteria.title`			| The title of the criterion.
`categories.criteria.description`	| The discrtiption of the criterion.
`categories.criteria.weight`		| The value that the student is assessed on.


###Example

```JSON
{
    "id": 1,
    "name": "Spreken",
    "cohort": "2015",
    "crebo": "9998745",
    "subject": "Nederlands",
    "status": "draft",
    "categories": [
    	{
        	"order": 1,
            "Name": "Category 1 ...",
    		"criteria": [
                {
                    "order": 1,
                    "title": "De student laat zien dat hij zich goed heeft									  voorbereid",
                    "description": "De examen kandidaat leest niet voor.",
                    "weight": "pass"
                }
            ]
		}
    ]
}
```

Availability
------------

**Version**

1.0.0-Alpha-3 or higher