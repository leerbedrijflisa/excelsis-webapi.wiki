Assessments PATCH
=================

`PATCH /assessments/{id}`

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`id`	| The Id of the assessment.

#####Field

Parameter 			| Description
--------------------|------------
`observation_id`	| The Id of the observation that belongs to the assessment.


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