Assessors GET list
==================

`GET /assessors/`

For common rules about the URI please check the common section on the home page.

Response
--------

Field     	| Description
------------|---------------------------------------------------------------------
`id`		| The id of the assessor.
`userName`	| The username of the assessor that was present during the assessment.
`firstname`	| The firstname of the assessor that was present during the assessment.
`lastname`	| The lastname of the assessor that was present during the assessment.

###Example

```JSON
[
	{
    	"id": 1,
    	"userName": "joostronkesagerbeek",
        "firstname": "Joost",
        "lastname": "Ronkes Agerbeek"
	}
]
```

Availability
------------

**Version**

1.0.0-alpha-4 or higher