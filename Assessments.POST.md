Assessments POST
================

`POST /assessments/{subject}/{cohort}/{name}/`

For common rules about the URI please check the common section on the home page.

parameters
---------------

#####Path

Parameter 			| Description
--------------------|--------------------------------------
`subject`			| The name of the subject of the exam.
`cohort`			| The cohort of the exam.
`name`				| The name of the exam.

Request
-------

Note: you can only start an assessment when the exam the assessment is copied from has the status published. If the exam does not have the status published the API will return a HTTP 422 with custom code 1213.

Field     			| Description															| ???	   | Allowed values
--------------------|-----------------------------------------------------------------------|----------|---------------
`student`			| This contains the data of the student.								| Optional
`student.name` 		| The name of the student the assessment belongs to.					| Optional | Letters and spaces.
`student.number` 	| The number of the student where the assessment belongs to.			| Optional | An eight digit number
`assessed`    		| The date and time when the assessment was taken.						| Required | UTC time
`assessors`   		| A list of all the assessors that where present during the assessment. | Required | A five digit number
`assessors.username`| The username of the assessor that was present during the assessment.	| Required | all characters

###Example

Request:

```JSON
{
	"student": {
    	"name": "Arthur",
    	"number": "99010896"
    },
    "assessed": "2015-11-29T12:00:00ZZ",
    "assessors": [
    	"joostronkesagerbeek",
        "petersnoek"
    ]
}
```

Response:

```JSON
{
    "id": 6,
    "assessed": "2015-11-29T12:00:00Z",
    "student": {
        "name": "Arthur",
        "number": "99010896"
    },
    "exam": {
        "name": "Spreken",
        "cohort": "2015",
        "crebo": "",
        "subject": "Nederlands"
    },
    "assessors": [
      {
          "userName": "joostronkesagerbeek",
          "firstName": "Joost",
          "lastName": "Ronkes Agerbeek"
      },
      {
          "userName": "petersnoek",
          "firstName": "Peter",
          "lastName": "Snoek"
      }
    ],
    "categories": [
      {
          "id": 1,
          "order": 1,
          "name": "categorie 1..............",
          "observations": [
            {
                "id": 76,
                "result": "",
                "criterion": {
                    "title": "De kandidaat moet voldoen aan:",
                    "description": "Beschrijving van de vraag",
                    "order": 1,
                    "weight": "excellent"
                },
                "marks": []
            }
         ]
      }
    ]
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher