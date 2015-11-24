Assessments PATCH
=================

`PATCH /assessments/{assessment}`

Request
-------

Action		| Field   								| Type
------------|---------------------------------------|-----------------------------
`Replace`	|`observations/{observation_id}/result` | string
`Replace`	|`observations/{observation_id}/marks` 	| string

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
