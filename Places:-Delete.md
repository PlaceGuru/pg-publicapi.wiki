```
DELETE /publicapi/places/{url}
```

#### URL parameters
- `url` The identifying url of a Place

## Example

#### JSON Request
```
DELETE https://place.guru/publicapi/places/onao39p-rmqj3rq-nnnkk2f?key=YOUR_API_KEY
```

#### JSON Response
```
{
  "message": "Place successfully deleted",
  "code": "200"
}
```