```
GET /publicapi/lists
```

Returns a collection of all your Lists.  
This does **not** include the places/lists attached to these lists.

## Example

#### JSON request

```
GET https://place.guru/publicapi/lists?key=YOUR_API_KEY
```

#### JSON response


```
[
    {
        "url": "snpxdnn-9wycamd-togvroq",
        "name": "My first API List",
        "description": "My List description goes here.",
        "published": true,
        "address": "SomeRoad 13, SomeCity",
        "phone_number": "123-45678-90",
        "email": "you@company.com",
        "view_counter": 0,
        "comments_enabled": true,
        "comment_counter": 0,
        "favourite_counter": 0,
        "mails_enabled": false,
        "videos": [
            "https://www.youtube.com/embed/zy41l5iYoBw",
            "https://player.vimeo.com/video/192438480"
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
        "links": [
            {
                "url": "http://my.site.com",
                "type": "website"
            },
            {
                "url": "https://twitter.com/myCompany",
                "type": "twitter"
            }
        ],
        "opening_hours": [
            {
                "note": "Business opening hours",
                "hours": [
                    {
                        "day": "1",
                        "open": "08:30",
                        "close": "17:00"
                    },
                    {
                        "day": "2",
                        "open": "08:30",
                        "close": "12:00"
                    },
                    {
                        "day": "2",
                        "open": "13:30",
                        "close": "17:00"
                    },
                    {
                        "day": "5",
                        "open": "08:30",
                        "close": "17:00"
                    }
                ]
            }
        ],
        "availability": [
            {
                "start": "1-1-2017",
                "end": "25-02-2017",
                "note": "Only available via phone"
            },
            {
                "start": "28-02-2017",
                "end": "14-03-2017",
                "note": "We're on ski break"
            }
        ],
        "images": [],
        "tags": [],
        "custom_url": null
    },
    {
        "url": "q1pwd1r-bj9uuqf-l8uzppb",
        "name": "Some other list",
        "description": "My List description goes here.",
        "published": true,
        "address": "SomeRoad 13, SomeCity",
        "phone_number": "123-45678-90",
        "email": "you@company.com",
        "view_counter": 0,
        "comments_enabled": true,
        "comment_counter": 0,
        "favourite_counter": 0,
        "mails_enabled": false,
        "videos": [],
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
        "links": [
            {
                "url": "http://my.site.com",
                "type": "website"
            }
        ],
        "opening_hours": [],
        "availability": [],
        "images": [],
        "tags": [],
        "custom_url": null
    }
]
```