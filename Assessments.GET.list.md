Assessments GET list
====================

`GET /assessments/`

Parameters
----------

#####Query

Parameter 		| Description	| Value 	| Combinable with
----------------|---------------|-----------|---------------
`assessor`		| This filters the assessments which are assessed by the given assessor | assessor username | `studentnumber`
`studentnumber`	| This filters the assessments which are made for the given student		| student number	| `asssessor`

`?assessor={assessor_username}&studentnumber={student_number}`

Response
--------

Field     				| Description
------------------------|---------------------------------------------------------------------
`id`					| The id of the assessment.
`student`				| This contains the data of the student.
`student.name`     		| The name of the student where the assessment belongs to.
`student.number` 		| The number of the student where the assessment belongs to.
`assessed` 				| The date and time when the assessment was taken.
`exam`					| This contains the data of the exam the assessment was based on.
`exam.name`				| The name of the exam.
`exam.cohort`			| The year the student taking the exam started there course.
`exam.crebo`			| The number of the course the student is part of.
`exam.subject`			| The name of the subject.
`assessors` 			| A list of all the assessors that where present during the assessment.
`assessors.userName` 	| The username of the assessor that was present during the assessment.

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
			"userName": "joostronkesagerbeek"
		}
    ]
}
```

Availability
------------

**Version**

1.0.0-alpha-2 or higher