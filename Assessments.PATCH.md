Assessments PATCH
=================

`PATCH /assessments/{assessment_id}`

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`{assessment_id}`	| The Id of the assessment.

#####Field

Parameter 			| Description
--------------------|------------
`{observation_id}`	| The Id of the observation that belongs to the assessment.


Request
-------

Action		| Field   								| Allowed values
------------|---------------------------------------|---------------
`Replace`	|`observations/{observation_id}/result` | text
`Replace`	|`observations/{observation_id}/marks` 	| text

###Example

```JSON
[
    {
		"action": "replace",
		"field": "observations/1/result",
		"value": "seen"
	}
]
```

Availability
------------

**Version**

1.0.0-alpha-2 or higher