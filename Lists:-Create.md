```
POST /publicapi/lists
```

## Example

#### JSON request

```
POST https://place.guru/publicapi/lists?key=YOUR_API_KEY
```

```JSON
{
  "name": "My first API List",
  "description": "My List description goes here.",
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
  "availability": [
    {
      "start" : "1-1-2017",
      "end": "25-02-2017",
      "note" : "Only available via phone"
    },
    {
      "start" : "28-02-2017",
      "end": "14-03-2017",
      "note" : "We're on ski break"
    }
  ],
  "opening_hours": [
    {
      "note": "Business opening hours",
      "hours": [
        {
          "day":"1",
          "open":"08:30",
          "close":"17:00"
        },
        {
          "day":"2",
          "open":"08:30",
          "close":"12:00"
        },
        {
          "day":"2",
          "open":"13:30",
          "close":"17:00"
        },
        {
          "day":"5",
          "open":"08:30",
          "close":"17:00"
        }
      ]
    }
  ],
  "tags": [ "tag", "your", "list" ],
  "custom_url": "my_custom_url"
}
```

#### JSON Response
Note the `url` field, this is the identifier of a List. 
```
{
  "url": "xljh6of-nuntyhp-n3mde0p",
  "name": "My first API List",
  "published": true,
  "mails_enabled": false,
  "comments_enabled": true,
  "description": "My List description goes here.",
  "address": "SomeRoad 13, SomeCity",
  "phone_number": "123-45678-90",
  "email": "you@company.com",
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
  "custom_url": "my_custom_url",
  "tags": [
    "tag",
    "your",
    "list"
  ]
}
```