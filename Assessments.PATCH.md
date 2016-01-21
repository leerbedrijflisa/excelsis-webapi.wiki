Assessments PATCH
=================

`PATCH /assessments/{id}`

For common rules about the URI please check the common section on the home page.

parameters
---------------

#####Path

Parameter 			| Description
--------------------|------------
`id`				| The Id of the assessment.

#####Field

Parameter 			| Description
--------------------|------------
`observation_id`	| The Id of the observation that belongs to the assessment.


Request
-------

Action		| Field   										| Allowed values
------------|-----------------------------------------------|---------------
`add`		|`observations/{observation_id}/marks`			| Letters
`replace`	|`observations/{observation_id}/studentnumber` 	| An eight digit number
`replace`	|`observations/{observation_id}/studentname` 	| Letters or spaces
`replace`	|`observations/{observation_id}/result` 		| `seen`, `unseen` or `notrated`
`replace`	|`observations/{observation_id}/marks` 			| An array of text.
`remove`	|`observations/{observation_id}/marks`			|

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

1.0.0-alpha-4 or higher