```
GET /publicapi/collections/{id}
```

#### URL parameters
- `id` The identifier of a Collection

Returns a single Collection by its `id`.

In addition to the properties of the collection, there is an extra array:

* `lists`  
This array contains all the Lists (and their Places) that belong to this Collection

## Example

#### JSON request

```
GET https://place.guru/publicapi/collections/snpxdnn-9wycamd-togvroq
```

#### JSON response


```
{
    "name": "My first Collection",
    "description": "My collection description",
    "published": false,
    "view_counter": 1,
    "comment_counter": 0,
    "id": "snpxdnn-9wycamd-togvroq",
    "images": [],
    "tags": [],
    "custom_url": null,
    "lists": [
        {
            "name": "My pretty list",
            "description": "Some description",
            "id": "te0qeor-zddoz2p-hpjxyhy",
            "images": [
                {
                    "id": 1,
                    "name": "DOQnVvNKkQK60KfhBT3B",
                    "mime": "image/jpeg",
                    "path": "DOQnVvNKkQK60KfhBT3B.jpeg",
                    "cover": true,
                    "options": {
                        "x1": 0,
                        "y1": 134,
                        "x2": 266,
                        "y2": 284
                    }
                }
            ],
            "places": [
                {
                    "name": "baracuda",
                    "description": null,
                    "country": "United Kingdom",
                    "region": "England",
                    "subregion": "Somerset",
                    "city": "Litton",
                    "geolat": 51.29018021,
                    "geolng": -2.58439732,
                    "id": "txdp6vs-ibplygk-c5apaja",
                    "images": [
                        {
                            "id": 11,
                            "name": "XvDb0AlRd9WzMcAbLPb4",
                            "mime": "image/jpeg",
                            "path": "XvDb0AlRd9WzMcAbLPb4.jpeg",
                            "cover": true,
                            "options": {
                                "x1": 276,
                                "y1": 165,
                                "x2": 715,
                                "y2": 494
                            }
                        }
                    ]
                },
                ...
            ],
            "mails_enabled": true,
            "comments_enabled": true,
            "open": false
        },
        ...
    ],
    "mails_enabled": true,
    "comments_enabled": true,
}
```