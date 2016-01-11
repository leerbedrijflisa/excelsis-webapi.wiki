Exams POST
==========

`POST /exams/`

Request
-------

Field     | Description															| ??? 	   | Allowed values
----------|---------------------------------------------------------------------|----------|--------------------
`subject` | The name of the subject this exam belongs to.						| Required | text
`cohort`  | The year the students that need to take exam started their course.	| Required | A year between 1900 and 2099
`name`    | The name of the exam.												| Required | text
`crebo`   | The unique number assigned to the course the exam belongs to. 		| Optional | A five digit number

Note: you are not allowed to send the field `status` to the POST.

###Example

```JSON
{
  "subject": "Software development",
  "cohort": "2012",
  "name": "Designing an application",
  "crebo": "99987"
}
```

Availability
------------

**Version**

1.0.0-alpha-4 or higher