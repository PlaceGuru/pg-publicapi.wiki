```
POST /publicapi/places/{url}/restore
```

#### URL parameters
- `url` The identifying url of a List

## Example

#### JSON Request
```
POST https://place.guru/publicapi/lists/onao39p-rmqj3rq-nnnkk2f/restore?key=YOUR_API_KEY
```

#### JSON Response
```
{
  "message": "List succesfully restored",
  "code": "200"
}
```