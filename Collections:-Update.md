```
PUT /publicapi/collections/{id}
```

#### URL parameters
- `id` The identifier of a Collection

#### Note
Updating a Collection uses the same structure as the one used for creating a Collection.  
If you want to empty a field, just add the key of the field, and an empty string/array after.

Fields that are not specified, won't be changed.

This API-endpoint only allows you to update the fields of a Collection. If you want to **add or remove Lists**, please refer to the corresponding page. 

## Example

#### Original Collection
```
{
  "url": "xljh6of-nuntyhp-n3mde0p",
  "name": "My first API Collection",
  "description": "Some basic description",
  "published": true,
  "comments_enabled": true,
  "mails_enabled": false,
  "tags": [ "tag", "your", "collection" ],
  "custom_url": "my_custom_url"
}
```

#### Desired changes

* We want to change the name to "My API Collection"
* We want to change the description to "My changed description goes here"
* We want to add the `tag` "awesome"

#### JSON Request

```
PUT https://place.guru/publicapi/collections/xljh6of-nuntyhp-n3mde0p
```

```
{
  // New name
  "name": "My API Collection",
  // New description
  "description": "My changed description goes here",
  // Previous tags + new tag
  "tags": [
    "tag",
    "your",
    "collection",
    "awesome"
  ],
}
```

#### JSON Response

```
{
  "url": "xljh6of-nuntyhp-n3mde0p",
  "name": "My API Collection",
  "description": "My changed description goes here",
  "published": true,
  "comments_enabled": true,
  "mails_enabled": false,
  "tags": [ "tag", "your", "collection", "awesome" ],
  "custom_url": "my_custom_url"
}
```