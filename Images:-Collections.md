## Add image to Collection
```
POST /publicapi/collections/{id}/images?key=YOUR_API_KEY
```

#### URL parameters
- `id` The identifier of a Collection

#### Arguments
- `image` (required)
  - **Valid values:** FILE with extension jpg, jpeg, png or gif

#### JSON Response

```
{
    "name": "MnKFKJ9hlbqIbR9PN0HH",
    "path": "MnKFKJ9hlbqIbR9PN0HH.png",
    "mime": "image/png",
    "id": 218
}
```

**Note:** The returned `id`, is the identifier of the image.  
This identifier is used when you want to remove the image from this Collection.  
The path is the filename of the image on our own server.  
You can view images by going to the url  
`https://place.guru/imagecache/{size}/{path}`

- `size` refers to the imagesize, valid options are: (sizes in pixels) 
    - `thumbnail` (max 120 x 90)
    - `extrasmall` (max 240 x 200)
    - `small` (max 480 x 320)
    - `medium` (max 640 x 480)
    - `large` (max 960 x 760)
    - `extralarge` (max 1200 x 980)
    - `original`
- `path` refers to the path attribute returned by the image


## Remove image from Collection
```
DELETE /publicapi/collections/{id}/images/{image_id}?key=YOUR_API_KEY
```

#### URL parameters
- `id` The identifier of a Collection
- `image_id` The id of the image you want to remove

#### Response

```
{
    "code": 200,
    "message": "Image successfully deleted"
}
```