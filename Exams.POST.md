Exams POST
==========

`POST /exams/`

For common rules about the URI please check the common section on the home page.

Request
-------

Field     | Description															| ??? 	   | Allowed values
----------|---------------------------------------------------------------------|----------|--------------------
`subject` | The name of the subject this exam belongs to.						| Required | text
`cohort`  | The year the students that need to take exam started their course.	| Required | A year between 1900 and 2099
`name`    | The name of the exam.												| Required | text
`crebo`   | The unique number assigned to the course the exam belongs to. 		| Optional | A five digit number

Note: a new exam always has the `status` draft. You may not post the `status` to the exam POST.

###Example

```JSON
{
  "subject": "Software development",
  "cohort": "2012",
  "name": "Designing an application",
  "crebo": "99987"
}
```

Response
--------

Field     	| Description
------------|---------------------------------------------------------------------------------------------------
`id`		| The id of the exam.
`name`		| The name of the exam.
`cohort`	| The year when the students the exam is made for started there course.
`crebo`		| The number of the course the exam is made for.
`subject`	| The subject of the exam.
`status`	| The status of the exam. The status will automatically be draft.
`categories`| A list of the categories an exam has. The categories will be added later and the list is now empty.

###Example

```JSON
{
  "id": 1,
  "name": "Software development",
  "cohort": "2012",
  "crebo": "99987",
  "subject": "Desingning an application",
  "status": "draft",
  "categories": []
}
```

Availability
------------

**Version**

1.0.0-alpha-4 or higher