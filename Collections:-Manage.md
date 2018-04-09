## Add Maps to Collections
```
POST /publicapi/collections/{id}/add
```

#### URL parameters
- `id` The identifier of a Collection

#### Arguments

- `lists` (optional)
  - **Valid values:** Array of ids for Lists you want to attach
    - **Example:** `[ "q0ialsa-olpru23-wfcppax" , "ycn1ly5-gpqwwrg-91yvi8a" ]`

## Example

#### JSON Request
```
POST https://place.guru/publicapi/collections/snpxdnn-9wycamd-togvroq/add
```

```
{
  "lists": [
    "q0ialsa-olpru23-wfcppax",
    "ycn1ly5-gpqwwrg-91yvi8a"
  ]
}
```

#### JSON Response

```
{
    "id": "snpxdnn-9wycamd-togvroq",
    "name": "My first API Collection",
    "description": "My description goes here.",
    "published": true,
    "view_counter": 0,
    "comments_enabled": true,
    "comment_counter": 0,
    "favourite_counter": 0,
    "mails_enabled": false,
    "images": [],
    "tags": [],
    "custom_url": null,
    "lists": [
        {
            "name": "Some other List",
            "id": "ycn1ly5-gpqwwrg-91yvi8a",
            "description": null,
            "places": [
               ...
            ]
        },
        {
            "name": "My first API List",
            "id": "q0ialsa-olpru23-wfcppax",
            "description": "My List description goes here.",
            "places": [
               ...
            ]
        }
    ]
}
```

## Remove Lists from Collections
```
POST /publicapi/collections/{id}/remove
```

#### URL parameters
- `id` The identifier of a Collection

#### Arguments

- `lists` (optional)
  - **Valid values:** Array of ids for Lists you want to remove
    - **Example:** `[ "azerty1-432rez43-432azer" , "qwerty45-432rez43-432azer" ]`

## Example

#### JSON Request
```
POST https://place.guru/publicapi/collections/snpxdnn-9wycamd-togvroq/remove
```

```
{
  "lists": [
    "azerty1-432rez43-432azer",
    "qwerty45-432rez43-432azer"
  ]
}
```

#### JSON Response

```
{
    "id": "snpxdnn-9wycamd-togvroq",
    "name": "My first API Collection",
    "description": "My description goes here.",
    "published": true,
    "comments_enabled": true,
    "comment_counter": 0,
    "favourite_counter": 0,
    "mails_enabled": false,
    "images": [],
    "tags": [],
    "custom_url": null,
    "lists": []
}
```