```
GET /publicapi/lists/{url}
```

#### URL parameters
- `url` The identifying url of a List

Returns a single list by its `url`.

In addition to the List's own properties, there is an extra array:

* `places`  
This array contains all the Places that belong to this List

## Example

#### JSON request

```
GET https://place.guru/publicapi/lists/snpxdnn-9wycamd-togvroq?key=YOUR_API_KEY
```

#### JSON response


```
{
    "id": 120,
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
    "opening_hours": {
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
    },
    "events": [
        {
            "name": "Awesome event",
            "start": "1-1-2017",
            "tstart": "09:00",
            "end": "25-02-2017",
            "tend": "19:00",
            "note": "Be there!"
        },
        {
            "name": "Another event",
            "start": "28-02-2017",
            "end": "14-03-2017"
        }
    ],
    "images": [],
    "tags": [
        "tag",
        "your",
        "list"
    ],
    "custom_url": "my_custom_url",
    "places": [
        {
            "name": "testName",
            "url": "ycn1ly5-gpqwwrg-91yvi8a",
            "description": null,
            "country": "Philippines",
            "region": "Bicol",
            "subregion": "Masbate",
            "city": "Balud",
            "geolat": 12,
            "geolng": 123
        },
        {
            "name": "My first API Place",
            "url": "q0ialsa-olpru23-wfcppax",
            "description": "My place description goes here.",
            "country": "Russia",
            "region": "Leningradskaya oblast'",
            "subregion": "Priozerskiy rayon",
            "city": "",
            "geolat": 60.54323196,
            "geolng": 30.32143211
        }
    ]
```