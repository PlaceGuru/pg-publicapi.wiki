```
GET /publicapi/custommarkers
```

Returns a collection of all available Custom Markers.  
The full path to these images is as follows:

`https://place.guru/{path}`

- `path` The path attribute of the Custom Marker you want to see

## Example

#### JSON request

```
GET https://place.guru/publicapi/custommarkers?key=YOUR_API_KEY
```

#### JSON response

```
[
    {
        "id": 1,
        "name": "Angel",
        "path": "/assets/stickers/Emotions/Angel.png",
        "category": "Emotions",
        "size_x": 45,
        "size_y": 45,
        "color": null
    },
    {
        "id": 2,
        "name": "Angry",
        "path": "/assets/stickers/Emotions/Angry.png",
        "category": "Emotions",
        "size_x": 45,
        "size_y": 45,
        "color": null
    },
    ...
    {
        "id": 352,
        "name": "giphy",
        "path": "/uploads/fV6fsBaW0mAM25PctzXS.gif",
        "category": "Custom",
        "size_x": 363,
        "size_y": 360,
        "color": null
    }
]
```