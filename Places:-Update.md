```
PUT /publicapi/places/{url}
```

#### URL parameters
- `url` The identifying url of a Place

#### Note
Updating a place uses the same structure as the one used for creating a Place.  
If you want to empty a field, just add the key of the field, and an empty string/array after.

Fields that are not specified, won't be changed.

Regarding arrays, such as `personas`, `tags`, `videos`, `links` and `events`:  
If you add them to your request, the whole previous array will be overwritten.  
So, if you already had 1 persona for example, if you want to add a 2nd, you have to send both personas in the request.

You can immediately add a Place to a Map by using the optional `map_url` attribute.

## Example

#### Original Place
```
{
  "url": "xljh6of-nuntyhp-n3mde0p",
  "name": "My first API Place",
  "geolat": "60.543232",
  "geolng": "30.321432",
  "map_url": "azerty-12345-qwerty",
  "description": "My place description goes here.",
  "published": true,
  "comments_enabled": true,
  "mails_enabled": false,
  "address": "SomeRoad 13, SomeCity",
  "phone_number": "123-45678-90",
  "email": "you@company.com",
  "videos": [
    "https://www.youtube.com/embed/zy41l5iYoBw",
    "https://player.vimeo.com/video/192438480"
  ],
  "links": [
    {
      "type" : "website",
      "url" : "http://my.site.com"
    },
    {
      "type" : "twitter",
      "url" : "https://twitter.com/myCompany"
    }
  ],
  "personas": [
    {
      "name": "Your name",
      "title": "Your company title"
    },
    {
      "name": "Your CTO's name",
      "title": "Company CTO"
    }
  ],
  "tags": [ "tag", "your", "place" ],
  "custom_url": "my_custom_url"
}
```

#### Desired changes

* We want to add the `tag` "awesome"
* We want to remove the `persona` "Your CTO's name"
* We want to remove all `videos`
* We want to change the `email` to "contact@company.com"
* We want to remove the `address`
* We want to attach a `custom_marker`

#### JSON Request

```
PUT https://place.guru/publicapi/places/xljh6of-nuntyhp-n3mde0p?key=YOUR_API_KEY
```

```
{
  // Previous tags + new tag
  "tags": [
    "tag",
    "your",
    "place",
    "awesome"
  ],

  // New array of personas which we want too see
  "personas": [
    {
      "name": "Your name",
      "title": "Your company title"
    }
  ],

  // Empty array to remove the videos
  "videos": [],

  // New e-mail address
  "email": "contact@company.com",

  // Empty address string to remove the address
  "address": "",

  // Attach Custom Marker with id 45
  "custom_marker": 45
}
```

#### JSON Response

```
{
  "url": "xljh6of-nuntyhp-n3mde0p",
  "name": "My first API Place",
  "geolat": "60.543232",
  "geolng": "30.321432",
  "description": "My place description goes here.",
  "published": true,
  "comments_enabled": true,
  "mails_enabled": false,
  "address": "",
  "phone_number": "123-45678-90",
  "email": "contact@company.com",
  "videos": [],
  "links": [
    {
      "type" : "website",
      "url" : "http://my.site.com"
    },
    {
      "type" : "twitter",
      "url" : "https://twitter.com/myCompany"
    }
  ],
  "personas": [
    {
      "name": "Your name",
      "title": "Your company title"
    }
  ],
  "tags": [ "tag", "your", "place", "awesome" ],
  "custom_url": "my_custom_url",
  "custom_marker": {
    "id": 45,
    "name": "Deliver-Food",
    "path": "/assets/stickers/Food%20and%20drinks/Deliver-Food.png",
    "category": "Food and drinks",
    "size_x": 45,
    "size_y": 45,
    "color": null
  }
}
```