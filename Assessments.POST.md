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

```JSON
{
	"student": {
    	"name": "Arthur",
    	"number": "99010896"
    },
    "assessed": "2015-11-29T12:00:00Z",
    "assessors": [
    	"joostronkesagerbeek",
        "petersnoek"
    ]
}
```

Request
-------

Field     										| Description
------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------
`id`											| The id of the assessment.
`assessed`										| The local time from the client when the assessment was started.
`student`										| An object containing the student data.
`student.name`									| The name of the student that is assessed.
`student.number`								| The student number of the student that is assessed.
`exam`											| An object containing the data of the exam the assessment is started from.
`exam.name`										| The name of the exam.
`exam.cohort`									| The year the student taking the exam started there course.
`exam.crebo`									| The number of the course the student is part of.
`exam.subject`									| The name of the subject of the assessment.
`assessors`										| An object containing the assessor(s) taking the exam.
`assessors.userName`							| The username of the assessor(s) taking the exam.
`assessors.firstName`							| The firstname of the assessor(s) taking the exam.
`assessors.lastName`							| The lastname of the assessor(s) taking the exam.
`categories`									| An object containing the categories of the exam.
`categories.id`									| The id of the catorie.
`categories.order`								| The order the categories are in.
`categories.name`								| The name of the categorie.
`categories.observations`						| An object containing the observation(s) of the categories.
`categories.observations.id`					| The id of the observation.
`categories.observations.result`				| The result of the criterion. This will be empty because the assessor has not filled in results yet.
`categories.observations.criterion`				| An object containing the criterion data of the observation.
`categories.observations.criterion.title`		| The title of the criterion.
`categories.observations.criterion.description`	| The description of the criterion.
`categories.observations.criterion.order`		| The order the criterion must be represented in.
`categories.observations.criterion.weight`		| The weight of the criterion. The weight determines how much difference this criterion will make on the result of the assessment.
`categories.observations.marks`					| The marks made by the assessor to help him remember stuff.


###Example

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