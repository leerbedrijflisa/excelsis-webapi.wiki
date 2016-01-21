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

Request:

```JSON
{
  "subject": "Software development",
  "cohort": "2012",
  "name": "Designing an application",
  "crebo": "99987"
}
```

Response:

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