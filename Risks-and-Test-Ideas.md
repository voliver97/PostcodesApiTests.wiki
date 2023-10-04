# Risks and Test Ideas

## Widespread Risks
•	Status code incorrect
•	Null response
•	Response not in accordance with expected schema
•	Verify number of postcodes returned
•	Incomplete data returned

## Test Ideas
•	For all: check widespread risks
•	Get 2 random postcodes.
o	Verify expected postcodes returned
o	Save longitudes and latitudes
•	Call Bulk Reverse Geocoding, with both longitudes and latitudes, a limit of 3 and radius of 500m. 
o	Ensure that the 2 expected postcodes are returned
o	Save all 6 returned postcodes and their longitudes and latitudes
•	Bulk lookup the postcodes
o	Verify postcodes returned are correct
o	Verify longitudes and latitudes returned are correct
•	Validate all 6 postcodes
o	Ensure they are validated
•	Autocomplete a few of the postcodes
o	Ensure the expected postcodes are returned
