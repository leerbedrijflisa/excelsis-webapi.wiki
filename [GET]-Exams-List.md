`GET /exams/`

Retrieves a list of all exams.

`GET /exams/{subject}/{cohort}`

Retrieves a list of exams by subject and cohort.

**Parameters**

None.

**Result**
```
[
    {
        "id": 1,
        "name": "Spreken",
        "cohort": "2015",
        "crebo": "9998745",
        "subject": "Nederlands"
    },
    …
]
```