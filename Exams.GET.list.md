Exams GET list
==============

`GET /exams/`

`GET /exams/?assessor={assessorname}`

`GET /exams/{subject}/{cohort}/`

`GET /exams/{subject}/{cohort}/?assessor={assessorname}`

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

