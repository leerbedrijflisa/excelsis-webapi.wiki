Team decisions
==============

Assessed is required:
---------------------

Sending the assed to the assessment.POST is required because we want save the clients time to the database. Using the server time and calculating what the clients time would at that moment would be to save it to the database is very complicated due to timezones. If you are interested why timezones are so complicated, please watch this video of computerphile on youtube, they give a interesting yet sort of short version why timeszones can break your brain https://www.youtube.com/watch?v=-5wpm-gesOY.

Decision made in version 1.0.0-alpha-1

Wrong filters return an empty 200 OK:
-------------------------------------

If the value in a filter is not correct the web API returns an 200 OK. It is a lot of work to implement error messages for the filter in the API and in the client(s) while it is not proofed this will give problems.

Decision made in version 1.0.0-alpha-5

Errors with multiple values return the values in an array:
----------------------------------------------------------

The client must concatenate the string. The messages that are separeted by "and" or "or" by a differenct error message so the client knows what to use. We provided that the application will be translated too french, spanish, english, dutch and german. This lanquages should not give grammer problems with the translation except the oxford comma. Example "draft, published, or inactive".

Decision made in version 1.0.0-alpha-5