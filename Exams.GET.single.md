Exams GET single
================

`GET /exams/{exam_subject}/{exam_cohort}/{exam_name}/`

Parameters
----------

#####Path

Parameter 		| Description
----------------|------------
`exam_subject`	| The name of the subject of the exam.
`exam_cohort`	| The year the student taking the exam started there course of the exam.
`exam_name`		| The name of the exam.


Response
--------

Field     							| Description
------------------------------------|--------------------------------------------
`id`								| The id of the exam.
`name`								| The name of the exam.
`cohort`							| The year the student taking the exam started there course.
`crebo`								| The number of the course the student is part of.
`subject`							| The name of the subject.
`categories`						| A list of categories that belongs to the exam.
`categories.order`					| The way the categories are ordered.
`categories.name`					| The name of the category that is shown on the exam.
`categories.criteria`				| A list of criteria that belongs to the category.
`categories.criteria.order`			| The way the criterion are ordered.
`categories.criteria.title`			| The title of the criterion.
`categories.criteria.description`	| The discrtiption of the criterion.
`categories.criteria.value`			| The value that the student is assessed on.


###Example

```JSON
{
    "id": 1,
    "name": "Spreken",
    "cohort": "2015",
    "crebo": "9998745",
    "subject": "Nederlands",
    "categories": [
    	{
        	"order": 1,
            "Name": "Category 1 ...",
    		"criteria": [
                {
                    "order": 1,
                    "title": "De student laat zien dat hij zich goed heeft									  voorbereid",
                    "description": "De examen kandidaat leest niet voor.",
                    "value": "voldoende"
                }
            ]
		}
    ]
}
```

Availability
------------

**Version**

1.0.0-Alpha-1 or higher