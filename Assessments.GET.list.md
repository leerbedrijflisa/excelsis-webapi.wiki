Assessments GET list
====================

`GET /assessments/`

For common rules about the URI please check the common section on the home page.

Parameters
----------

#####Query

Parameter 		| Description	| Value 	| Combinable with
----------------|---------------|-----------|---------------
`assessors`		| This filters the assessments which are assessed by the given assessor | assessor username | `student`
`,,`			| This will find the assessment which are assessed by all the assessors you have given.|`+` operator | `assessors`
`,,`			| This will find the assessment which are assessed by atleast one of the assessors you have given.|`,` operator | `assessors`
`student`	| This filters the assessments which are made for the given student		| student number	| `assessors`

`?assessors={assessor}&student={studentnumber}`

`?assessors={assessor,assessor}&student={studentnumber}`

`?assessors={assessor+assessor}&student={studentnumber}`

Note: if you filter on a value where you cannot filter on the filter will be ignored and the result returned will not be filtered.

Response
--------

Field     				| Description
------------------------|---------------------------------------------------------------------
`id`					| The id of the assessment.
`assessed` 				| The date and time when the assessment was taken.
`student`				| This contains the data of the student.
`student.name`     		| The name of the student where the assessment belongs to.
`student.number` 		| The number of the student where the assessment belongs to.
`exam`					| This contains the data of the exam the assessment was based on.
`exam.name`				| The name of the exam.
`exam.cohort`			| The year the student taking the exam started there course.
`exam.crebo`			| The number of the course the student is part of.
`exam.subject`			| The name of the subject.
`assessors` 			| A list of all the assessors that where present during the assessment.
`assessors.userName` 	| The username of the assessor that was present during the assessment.
`assessors.firstName`	| The firstname of the assessor that was present during the assessment.
`assessors.lastName`	| The lastname of the assessor that was present during the assessment.

###Example
```JSON
{
	"id": 1,
    "student":{
		"name": "Arthur",
		"number": "99024308"
    },
	"assessed": "2015-11-18T12:09:34",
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
		}
    ]
}
```

Availability
------------

**Version**

1.0.0-alpha-4 or higher