```
GET /publicapi/places
```

Returns a collection of all your Places.  

## Example

#### JSON request

```
GET https://place.guru/publicapi/places?key=YOUR_API_KEY
```

#### JSON response

```
[
    {
        "url": "onao39p-rmqj3rq-nnnkk2f",
        "name": "My second API Place",
        "description": "My place description goes here.",
        "geolat": 60.54323196,
        "geolng": 30.32143211,
        "country": "Russia",
        "region": "Leningradskaya oblast'",
        "subregion": "Priozerskiy rayon",
        "city": "",
        "address": "SomeRoad 13, SomeCity",
        "phone_number": "123-45678-90",
        "email": "you@company.com",
        "suggested_address": "41K-17, Leningradskaya oblast', Russia, 188730",
        "published": true,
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
        "images": [
            {
                "id": 214,
                "name": "CDryF4xjVDqgIAkOHqWZ",
                "mime": "image/jpeg",
                "path": "CDryF4xjVDqgIAkOHqWZ.jpeg"
            }
        ],
        "tags": [
            {
                "id": 103,
                "name": "tag"
            },
            {
                "id": 104,
                "name": "your"
            },
            {
                "id": 105,
                "name": "place"
            }
        ],
        "custom_url": null,
        "custom_marker": [
            {
                "id": 32,
                "name": "Cheese",
                "path": "/assets/stickers/Food%20and%20drinks/Cheese.png",
                "category": "Food and drinks",
                "size_x": 45,
                "size_y": 45,
                "color": null
            }
        ]
    },
    {
        "url": "xljh6of-nuntyhp-n3mde0p",
        "name": "My first API Place",
        "description": "My place description goes here.",
        "geolat": 60.54323196,
        "geolng": 30.32143211,
        "country": "Russia",
        "region": "Leningradskaya oblast'",
        "subregion": "Priozerskiy rayon",
        "city": "",
        "address": "SomeRoad 13, SomeCity",
        "phone_number": "123-45678-90",
        "email": "you@company.com",
        "suggested_address": "41K-17, Leningradskaya oblast', Russia, 188730",
        "published": true,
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
        "tags": [
            {
                "id": 103,
                "name": "tag"
            },
            {
                "id": 104,
                "name": "your"
            },
            {
                "id": 105,
                "name": "place"
            }
        ],
        "custom_url": "my_custom_url",
        "custom_marker": [
            {
                "id": 32,
                "name": "Cheese",
                "path": "/assets/stickers/Food%20and%20drinks/Cheese.png",
                "category": "Food and drinks",
                "size_x": 45,
                "size_y": 45,
                "color": null
            }
        ]
    }
]
```