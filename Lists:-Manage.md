## Add Places/Lists to Lists
```
POST /publicapi/lists/{url}/add
```

#### URL parameters
- `url` The identifying url of a List

#### Arguments

- `places` (optional)
  - **Valid values:** Array of urls for places you want to attach
    - **Example:** `[ "q0ialsa-olpru23-wfcppax" , "ycn1ly5-gpqwwrg-91yvi8a" ]`
- `children` (optional)
  - **Valid values:** Array of urls for lists you want to attach
    - **Example:** `[ "q1pwd1r-bj9uuqf-l8uzppb" , "listty45-432rez43-432aqaz" ]`

## Example

#### JSON Request
`POST https://place.guru/publicapi/lists/snpxdnn-9wycamd-togvroq/add?key=YOUR_API_KEY`

```
{
  "places": [
    "q0ialsa-olpru23-wfcppax",
    "ycn1ly5-gpqwwrg-91yvi8a"
  ],
  "children": [
    "q1pwd1r-bj9uuqf-l8uzppb",
    "listty45-432rez43-432aqaz"
  ]
}
```

#### JSON Response

```
{
    "url": "snpxdnn-9wycamd-togvroq",
    "name": "My first API Place",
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
    "links": [],
    "opening_hours": [],
    "availability": [],
    "images": [],
    "tags": [],
    "custom_url": null,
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
    ],
    "children": [
        {
            "name": "My first API List",
            "url": "q1pwd1r-bj9uuqf-l8uzppb",
            "description": "My list description goes here."
        },
        {
            "name": "My other API List",
            "url": "listty45-432rez43-432aqaz",
            "description": "My list description goes here."
        }
    ],
    "invited": []
}
```

## Remove places/lists to lists
```
POST /publicapi/lists/{url}/remove
```

#### URL parameters
- `url` The identifying url of a List

#### Arguments

- `places` (optional)
  - **Valid values:** Array of urls for places you want to remove
    - **Example:** `[ "azerty1-432rez43-432azer" , "qwerty45-432rez43-432azer" ]`
- `children` (optional)
  - **Valid values:** Array of urls for lists you want to remove
    - **Example:** `[ "listay1-432rez43-432azer" , "listty45-432rez43-432aqaz" ]`

## Example

#### JSON Request
`POST https://place.guru/publicapi/lists/snpxdnn-9wycamd-togvroq/remove?key=YOUR_API_KEY`

```
{
  "places": [
    "azerty1-432rez43-432azer",
    "qwerty45-432rez43-432azer"
  ],
  "children": [
    "listay1-432rez43-432azer",
    "listty45-432rez43-432aqaz"
  ]
}
```

#### JSON Response

```
{
    "url": "snpxdnn-9wycamd-togvroq",
    "name": "My first API Place",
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
    "links": [],
    "opening_hours": [],
    "availability": [],
    "images": [],
    "tags": [],
    "custom_url": null,
    "places": [],
    "children": [],
    "invited": []
}
```