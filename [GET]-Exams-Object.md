`GET /exams/{subject}/{cohort}/{name}/`

Retrieves an exam with a list of all questions belonging to the specific exam.

**Parameters**

None.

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
    	    "order": 1,
            "title": "De student laat zien dat hij zich goed heeft voorbereid",
    	    "description": "De examen kandidaat leest niet voor.",
    	    "value": "voldoende"
		},
		…
	]
}
```

