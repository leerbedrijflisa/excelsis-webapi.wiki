Assessments POST
================

`POST /assessment/{subject}/{cohort}/{name}/`

Request
-------

Field     			| Description															| ???	   | Allowed values
--------------------|-----------------------------------------------------------------------|----------|--------------
`studentName` 		| The name of the student where the assessment belongs to.				| Optional | text
`studentNumber` 	| The number of the student where the assessment belongs to.			| Optional | year
`assessed`    		| The date and time when the assessment was taken.						| Required | text
`assessors`   		| A list of all the assessors that where present during the assessment. | Required | `\d{5}`
`assessors.username`| The username of the assessor that was present during the assessment.	| Required | text

###Example

```JSON
{
    "studentName": "Arthur",
    "studentNumber": "99024308",
    "assessed": "2015-11-18T12:09:34Z",
    "assessors": [
    	{
         	"userName": "joostronkesagerbeek"
    	}
    ]
}
```

Availability
------------

**Version**

1.0.0 or higher
