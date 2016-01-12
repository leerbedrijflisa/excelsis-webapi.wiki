Assessments GET single
======================

`GET /assessments/{id}`

For common rules about the URI please check the common section on the home page.

Parameters
----------

#####Path

Parameter 			| Description
--------------------|------------
`id`				| The id of the assessment.

Response
--------

Field     										| Description
------------------------------------------------|------------------------------------
`id`											| The Id of the assessment.
`student`										| This contains the data of the student.
`student.name`     								| The name of the student
`student.number`		 						| The number of the student
`assessed` 										| The date and time when the assessment was taken.
`exam`											| This contains the data of the exam the assessment was based on.
`exam.name`										| The name of the exam.
`exam.cohort`									| The year the student taking the exam started there course.
`exam.crebo`									| The number of the course the student is part of.
`exam.subject`									| The name of the subject.
`assessors` 									| A list of all the assessors that were present during the assessment.
`assessors.userName` 							| The username of the assessor.
`categories`									| A list of categories.
`categories.order`								| The way the categories are ordered.
`categories.name`								| The name of the category.
`categories.observations`						| A list of observations filled in by the assessor.
`categories.observations.id`					| The Id of the observation.
`categories.observations.result` 				| The answer the assessor has given to that question.
`categories.observations.marks`					| Assessors can set special marks to remember themselfs to check or revaluate that question later.
`categories.observations.criterion`				| Criterion gives extra information for the observation.
`categories.observations.criterion.title`		| The title of the criterion.
`categories.observations.criterion.description`	| The discrtiption of the criterion, that explains the title.
`categories.observations.criterion.order`		| The way the criterion are ordered.
`categories.observations.criterion.weight`		| The value that the student is assessed on.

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
                    "marks": [
                    	"remember"
                    ],
                    "criterion": {
                        "title": "De kandidaat moet voldoen aan:",
                        "description": "Beschrijving van de vraag",
                        "order": 1,
                        "weight": "Goed"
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