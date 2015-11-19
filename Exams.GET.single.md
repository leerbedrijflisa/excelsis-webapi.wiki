Exams GET single
================

`GET /exams/{subject}/{cohort}/{name}/`

Response
--------

Field     					| Description
----------------------------|----------------------------------------------------------
`id`						| The id of the exam.
`name`						| The name of the exam.
`cohort`					| The year the student taking the exam started there course.
`crebo`						| The number of the course the student is part of.
`subject`					| The name of the subject.
`criteria`					| A list of criteria that belongs to the exam.
`criteria.order`			| The way the criterion are ordered.
`criteria.title`			| The title of the criterion.
`criteria.description`		| The discrtiption of the criterion.
`criteria.value`			| The value that the student is assessed on.


###Example

```JSON
{
    "id": 1,
    "name": "Spreken",
    "cohort": "2015",
    "crebo": "9998745",
    "subject": "Nederlands",
    "criteria": [
    	{
    	    "order": 1,
            "title": "De student laat zien dat hij zich goed heeft voorbereid",
    	    "description": "De examen kandidaat leest niet voor.",
    	    "value": "voldoende"
		}
	]
}
```

Availability
------------

**Version**

1.0.0 or higher

