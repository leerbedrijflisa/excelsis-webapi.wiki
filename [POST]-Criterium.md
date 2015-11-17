`POST /criteria/{exam_ID}/`

Creates a new criterium.

**Parameters**
```
{
   "order":"1",
   "title": "De student laat zien dat hij zich goed voorbereid heeft.",
   "description" : "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ",
   "Value" : "voldoende"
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
            "title": "De student laat zien dat hij zich goed voorbereid heeft.",
            "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
            "value": "onvoldoende"
        },
    	…
    ]
}
```
