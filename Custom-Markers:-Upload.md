```
POST /publicapi/custommarkers
```

#### Arguments
- `image` (required)
  - **Valid values:** FILE with extension jpg, jpeg, png or gif, maximum 100 kB

**Note:** For optimal usage, we suggest that you upload a square image.

## JSON Response

```
{
    "name": "Assets-86",
    "path": "/uploads/LeWF2IP4zazfK5pTQNVK.png",
    "category": "Custom",
    "size_x": 65,
    "size_y": 65,
    "id": 356
}
```

## Attaching a Custom Marker to a Place

Please refer to the [updating a place](https://github.com/Dobbelsteen/pg-publicapi/wiki/Places:-Update) page.  
To attach a Custom Marker to a Place, simply add the `custom_marker` field to your request, with the `id` of the marker you want to attach.