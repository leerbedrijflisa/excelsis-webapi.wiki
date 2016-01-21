Exams GET single
================

`GET /exams/{subject}/{cohort}/{name}/`

For common rules about the URI please check the common section on the home page.

Parameters
----------

#####Path

Parameter   | Description
------------|------------
`subject`	| The name of the subject of the exam.
`cohort`	| The year the student taking the exam started there course of the exam.
`name`		| The name of the exam.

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
`categories.id`						| The id of the category.
`categories.order`					| The way the categories are ordered.
`categories.name`					| The name of the category that is shown on the exam.
`categories.criteria`				| A list of criteria that belongs to the category.
`categories.criteria.id`			| The id of the criteria.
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
    "crebo": "",
    "subject": "Nederlands",
    "status": "draft",
    "categories": [
    {
        "id": 1,
        "order": 1,
        "name": "categorie 1..............",
        "criteria": [
        {
            "id": 1,
            "order": 1,
            "title": "De kandidaat moet voldoen aan:",
            "description": "Beschrijving van de vraag",
            "weight": "excellent"
        }]
	}]
}
```

Availability
------------

**Version**

1.0.0-Alpha-5 or higher