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

Action		| Field   										| Allowed values
------------|-----------------------------------------------|---------------
`Replace`	|`observations/{observation_id}/studentnumber` 	| An eight digit number
`Replace`	|`observations/{observation_id}/studentname` 	| text
`Replace`	|`observations/{observation_id}/result` 		| `seen`, `notseen` or `notrated`
`Replace`	|`observations/{observation_id}/marks` 			| An array of text.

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

1.0.0-alpha-3 or higher