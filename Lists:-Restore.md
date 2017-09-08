```
POST /publicapi/maps/{url}/restore
```

#### URL parameters
- `url` The identifying url of a Map

## Example

#### JSON Request
```
POST https://place.guru/publicapi/maps/onao39p-rmqj3rq-nnnkk2f/restore?key=YOUR_API_KEY
```

#### JSON Response
```
{
  "message": "Map successfully restored",
  "code": "200"
}
```