```
GET /publicapi/collections
```

Returns a collection of all your Collections.  
This does **not** include the places attached to these collections.

## Example

#### JSON request

```
GET https://place.guru/publicapi/collections
```

#### JSON response


```
[
    {
        "id": "snpxdnn-9wycamd-togvroq",
        "name": "My first API Collection",
        "description": "My Collection description goes here.",
        "published": true,
        "view_counter": 0,
        "comments_enabled": true,
        "comment_counter": 0,
        "favourite_counter": 0,
        "mails_enabled": false,
        "images": [],
        "tags": [],
        "custom_url": null
    },
    {
        "id": "q1pwd1r-bj9uuqf-l8uzppb",
        "name": "Some other Collection",
        "description": "My Collection description goes here.",
        "published": true,
        "view_counter": 0,
        "comments_enabled": true,
        "comment_counter": 0,
        "favourite_counter": 0,
        "mails_enabled": false,
        "images": [],
        "tags": [],
        "custom_url": null
    }
]
```