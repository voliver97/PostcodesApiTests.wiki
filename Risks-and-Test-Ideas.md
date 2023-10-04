# Risks and Test Ideas

## Widespread Risks
* Status code incorrect
* Null response
* Response not in accordance with expected schema
* Verify number of postcodes returned
* Incomplete data returned

## Test Ideas
For all: check widespread risks
* Get 2 random postcodes.
  * Verify expected postcodes returned
  * Save longitudes and latitudes
* Call Bulk Reverse Geocoding, with both longitudes and latitudes, a limit of 3 and radius of 500m. 
  * Ensure that the 2 expected postcodes are returned
  * Save all 6 returned postcodes and their longitudes and latitudes
  * Verify that distance is within the expected distance
* Bulk lookup the postcodes
  * Verify postcodes returned are correct
  * Verify longitudes and latitudes returned are correct
* Validate all 6 postcodes
  * Ensure they are validated
* Autocomplete a few of the postcodes
  * Ensure the expected postcodes are returned
