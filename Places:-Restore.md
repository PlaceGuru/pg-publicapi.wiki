```
POST /publicapi/places/{id}/restore
```

#### URL parameters
- `id` The identifier of a place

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