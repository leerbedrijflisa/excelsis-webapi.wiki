Assessments POST
================

`POST /assessments/{subject}/{cohort}/{name}/`

Request
-------

Field     			| Description															| ???	   | Allowed values
--------------------|-----------------------------------------------------------------------|----------|---------------
`student`			| This contains the data of the student.								| Optional | not applicable
`student.name` 		| The name of the student the assessment belongs to.					| Optional | text
`student.number` 	| The number of the student where the assessment belongs to.			| Optional | year
`assessed`    		| The date and time when the assessment was taken.						| Required | text
`assessors`   		| A list of all the assessors that where present during the assessment. | Required | A five digit number
`assessors.username`| The username of the assessor that was present during the assessment.	| Required | text

###Example

```JSON
{
	"student": {
    	"name": "Arthur",
    	"number": "99024308"
    },
    "assessed": "2015-11-18T12:09:34Z",
    "assessors": ["joostronkesagerbeek"]
}
```

Availability
------------

**Version**

1.0.0-alpha-2 or higher