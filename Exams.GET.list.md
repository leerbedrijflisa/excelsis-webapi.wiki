Exams GET list
==============

`GET /exams/`



Parameters
----------

#####Path

Parameter 		| Description
----------------|------------
`exam_subject`	| This filters the exams on subject.
`exam_cohort`	| This filters the exams on cohort.

`GET /exams/{exam_subject}/{exam_cohort}/`

#####Query

Parameter 		| Description	| Value
----------------|---------------|-----------
`assessor`		| This orders the exams on the last 10 made assessments the past year by the assessor | assessor username

`?assessor={assessor_username}`



Response
--------

Field     					| Description
----------------------------|-----------------------------------------------------------
`id`						| The id of the exam.
`name`						| The name of the exam.
`cohort`					| The year the student taking the exam started there course.
`crebo`						| The number of the course the student is part of.
`subject`					| The name of the subject.

###Example

```JSON
[
    {
        "id": 1,
        "name": "Spreken",
        "cohort": "2015",
        "crebo": "9998745",
        "subject": "Nederlands"
    }
]
```

Availability
------------

**Version**

1.0.0-alpha-1 or higher