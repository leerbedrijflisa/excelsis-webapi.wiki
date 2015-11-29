Assessments GET single
======================

`GET /assessments/{assessment_id}`

Parameters
----------

#####Path

Parameter 			| Description
--------------------|------------
`{assessment_id}`	| The id of the assessment.

Response
--------

Field     										| Description
------------------------------------------------|------------------------------------
`id`											| The Id of the assessment.
`student`										| This contains the data of the student.
`student.name`     								| The name of the student where the assessment belongs to.
`student.number`		 						| The number of the student where the assessment belongs to.
`assessed` 										| The date and time when the assessment was taken.
`exam`											| This contains the data of the exam the assessment was based on.
`exam.name`										| The name of the exam.
`exam.cohort`									| The year the student taking the exam started there course.
`exam.crebo`									| The number of the course the student is part of.
`exam.subject`									| The name of the subject.
`assessors` 									| A list of all the assessors that where present during the assessment.
`assessors.userName` 							| The username of the assessor that was present during the assessment.
`categories`									| A list of categories that belongs to the exam.
`categories.order`								| The way the categories are ordered.
`categories.name`								| The name of the category that is shown on the exam.
`categories.observations`						| A list of observations filled in by the assessor.
`categories.observations.id`					| The Id of the observation.
`categories.observations.result` 				| The answer the assessor has given to that question.
`categories.observations.marks`					| Assessors can set special marks to remember themselfs to check of revaluate that question later.
`categories.observations.criterion`				| Criterion gives extra information for the observation.
`categories.observations.criterion.title`		| The title of the criterion.
`categories.observations.criterion.description`	| The discrtiption of the criterion.
`categories.observations.criterion.order`		| The way the criterion are ordered.
`categories.observations.criterion.value`		| The value that the student is assessed on.

###Example
```JSON
{
	"id": 1,
    "student": {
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
    ],
    "categories": [
    	{
        	"order": 1,
            "Name": "Category 1 ...",
            "observations": [
                {
                    "id": 1,
                    "result": "",
                    "marks": "",
                    "criterion": {
                        "title": "De kandidaat moet voldoen aan:",
                        "description": "Beschrijving van de vraag",
                        "order": 1,
                        "value": "Goed"
                    }
                }
            ]
		}
	]
}
```

Availability
------------

**Version**

1.0.0-alpha-2 or higher