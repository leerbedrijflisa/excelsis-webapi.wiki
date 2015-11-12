`GET /exams/{subject}/{name}/{cohort}`

Retrieves an exam with a list of all questions belonging to the specific exam.

**Parameters**

TBD.

**Result**
```
{
    "id": 1,
    "name": "Spreken",
    "cohort": "2015",
    "crebo": "9998745",
    "subject": "Nederlands"
    "criterium": [
    {
        "id": 1,
        "order": 1,
        "description": "De examen kandidaat leest niet voor.",
        "value": "voldoende"
    },
    …
}
```

