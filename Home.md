# Place.Guru public API documentation

## The API is currently undergoing some maintenance and updating. Check back again soon.

**ALL public api calls require the affix** `?key=YOUR_API_KEY`

`POST`, `PUT` and `DELETE` requests can either be made with **form data** or **JSON-objects**  


## Request Headers

Request headers are usually
```
Content-Type: application/json
```

The exceptions are the API endpoints where you upload Images or Custom Markers.  


Refer to the menu on the right for detailed information about all API endpoints.



## Possible error messages

When you're unauthorised or your API key is invalid, you get a 401 response message.
```
{
    "message": "Valid api key required",
    "code": "401"
}
```

When you want to update, get a certain Place or Map and it's not found, you get a 404.
```
{
    "message": "Item not found",
    "code": "404"
}
```