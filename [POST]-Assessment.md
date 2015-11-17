`POST /assessment/{subject}/{name}/{cohort}/`

Creates a new assessment.

**Parameters**
```
{
    "studentname":"Arthur", //optional
    "studentnumber":"99024308", //optional
    "assessed":"2015-09-29T14:07:34Z",
    "assessors": [{
          "username": "joostronkesagerbeek"
    }]
}
```
**Result**
```
{
    "studentname":"Arthur",
    "studentnumber":"99024308",
    "assessed":"2015-09-29T14:07:34Z",
    "assessors": [
        {
              "username": "joostronkesagerbeek"
        },
    	…
    ],
    "exams": {
        "name": "Luisteren",
        "cohort": "2015",
        "crebo": "90093423",
        "subject": "Engels"
    },
    "observations": [
        {
            "id": 8,
            "result": "",
            "marks": "",
            "criterium": {
                "order": 1,
                "title": "De student laat zien dat hij zich goed heeft voorbereid",
                "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",                
                "value": "goed"
            }
        },
        …
	]
}
```
