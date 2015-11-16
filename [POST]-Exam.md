
`POST /exams/{exam_ID}`

Creates a new exam.

**Parameters**
```
{
    "Name": "Luisteren",
    "Subject": "Nederlands",
    "Cohort": "2015",
    "Crebo": "90093423"
}
```
**Result**
```
{
    "id": 1,
    "name": "Luisteren",
    "cohort": "2015",
    "crebo": "90093423",
    "subject": "Nederlands"
    "criterium": [
    { 
        …       
    },
    …
}
```
