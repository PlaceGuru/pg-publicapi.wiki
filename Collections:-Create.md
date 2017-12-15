```
POST /publicapi/collections
```

## Example

#### JSON request

```
POST https://place.guru/publicapi/collections
```

```JSON
{
  "name": "My first API Collection",
  "description": "My Collection description goes here.",
  "published": true,
  "comments_enabled": true,
  "mails_enabled": false,
  "tags": [ "tag", "your", "collection" ],
  "custom_url": "my_custom_url"
}
```

#### JSON Response

```
{
  "id": "xljh6of-nuntyhp-n3mde0p",
  "name": "My first API Collection",
  "published": true,
  "mails_enabled": false,
  "comments_enabled": true,
  "description": "My Collection description goes here.",
  "custom_url": "my_custom_url",
  "tags": [
    "tag",
    "your",
    "collection"
  ]
}
```