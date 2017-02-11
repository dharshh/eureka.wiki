1) http://127.0.0.1:8000/api/create_provider/ - POST

To create a new provider

payload:

{ "provider_name" : "Tommy Store", "provider_description" : "I am another dummy data too", "category_id" : "1", "subcategory_id" : "1", "country_id" : "1", "state_id" : "1", "city_id" : "1", "locality_id" : "2", "pin_code" : "560067", "landmark" : "Roopena agraharaa", "address" : "This is my address tooo", "latitude" : "123452", "longitude" : "254321" }

2) http://127.0.0.1:8000/api/provider/id - GET

To get details of a particular provider

3) http://127.0.0.1:8000/api/providers - GET

To get details of all published providers

4)  http://127.0.0.1:8000/api/providers/?published=1&city_id=1 - Get

Pass city_id, locality_id, category_id, subcategory_id in the query params to get corresponding details

5) http://127.0.0.1:8000/api/category/?query=fas - GET

To get published category in the automcomplete