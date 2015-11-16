`POST /criteria/{exam_ID}/`

Creates a new criterium.

**Parameters**
```
{
   "order":"1",
   "description" : "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ",
   "Value" : "onvoldoende"
}
```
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
            "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
            "value": "onvoldoende"
        },
    	…
    ]
}
```
