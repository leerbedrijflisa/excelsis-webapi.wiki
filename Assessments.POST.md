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
    	"number": "99024308"
    },
    "assessed": "2015-11-18T12:09:34Z",
    "assessors": [
    	"joostronkesagerbeek"
    ]
}
```

Availability
------------

**Version**

1.0.0-alpha-5 or higher