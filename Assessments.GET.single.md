Assessments GET single
======================

`GET /assessments/{id}`

Response
--------

Field     									| Description
--------------------------------------------|----------------------------------------------------------------------------
`id`										| The Id of the assessment.
`studentName`     							| The name of the student where the assessment belongs to.
`studentNumber` 							| The number of the student where the assessment belongs to.
`assessed` 									| The date and time when the assessment was taken.
`exam`										| This contains the data of the exam the assessment was based on.
`exam.name`									| The name of the exam.
`exam.cohort`								| The year the student taking the exam started there course.
`exam.crebo`								| The number of the course the student is part of.
`exam.subject`								| The name of the subject.
`assessors` 								| A list of all the assessors that where present during the assessment.
`assessors.userName` 						| The username of the assessor that was present during the assessment.
`observations`								| A list of observations filled in by the assessor.
`observations.id`							| The Id of the observation.
`observations.result` 						| The answer the assessor has given to that question.
`observations.marks`						| Assessors can set special marks to remember themselfs to check of revaluate that question later.
`observations.criterion`					| 
`observations.criterion.title`				| The title of the criterion.
`observations.criterion.description`		| The discrtiption of the criterion.
`observations.criterion.order`				| The way the criterion are ordered.
`observations.criterion.value`				| The value that the student is assessed on.

###Example
```JSON
{
	"id": 1,
	"studentName": "Arthur",
	"studentNumber": "99024308",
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
    ],
	"observations": [
    	{
			"id": 1,
			"result": "",
			"marks": "",
			"criterion": 
        	{
				"title": "De kandidaat moet voldoen aan:",
				"description": "Beschrijving van de vraag",
				"order": 1,
				"value": "Goed"
			}
		}
    ]
}
```

Availability
------------

**Version**
1.0.0 or higher

