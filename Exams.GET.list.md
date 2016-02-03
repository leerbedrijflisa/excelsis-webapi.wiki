Exams GET list
==============

`GET /exams/`

Returns all exams.

For common rules about the URI please check the common section on the home page.

Parameters
----------

#####Path

Parameter 		| Description
----------------|------------
`subject`		| This filters the exams on subject.
`cohort`		| This filters the exams on cohort.

`GET /exams/{subject}/{cohort}/`

#####Query

Parameter 		| Description	| Value
----------------|---------------|-----------
`assessors`		| This orders the exams on the last 10 made assessments the past year by the assessor | assessor username.
`status`		| This filters the exams on which status they contain.| `draft`, `published` or `inactive`

`?assessors={assessor}&status={status}`



Response
--------

Field     					| Description
----------------------------|-----------------------------------------------------------
`id`						| The id of the exam.
`name`						| The name of the exam.
`cohort`					| The year the student taking the exam started there course.
`crebo`						| The number of the course the student is part of.
`subject`					| The name of the subject.
`status`					| The status of the exam. This can be 'published' or 'draft'.

###Example

```JSON
[
    {
        "id": 1,
        "name": "Spreken",
        "cohort": "2015",
        "crebo": "9998745",
        "subject": "Nederlands",
        "status": "draft"
    }
]
```

Availability
------------

**Version**

1.0.0-alpha-6 or higher