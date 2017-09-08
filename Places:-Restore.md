```
POST /publicapi/places/{url}/restore
```

#### URL parameters
- `url` The identifying url of a place

## Example

#### JSON Request
```
POST https://place.guru/publicapi/places/onao39p-rmqj3rq-nnnkk2f/restore?key=YOUR_API_KEY
```

#### JSON Response
```
{
  "message": "Place successfully restored",
  "code": "200"
}
```