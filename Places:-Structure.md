This is the complete structure for a Place, excluding images.  
Only a couple of fields are required (`name` and either `geolat` & `geolng` or `address`), and these are only required when creating a new Place.

This is basically the *model* used when creating or updating Places.

- `name` (required)
  - **Valid values:** Text string of maximum 45 characters
- `geolat` (required without address)
  - **Valid values:** Latitude between -90 and 90
- `geolng` (required without address)
  - **Valid values:** Longitude between -180 and 180
- `address` (required without geolat & geolng)
  - **Valid values:** Text string of maximum 255 characters
  - **Note:** If you add places without the `geolat` and `geolng` attributes, and only an address, our server will figure out the appropriate coordinates based on the `address` attribute. This can take a few moments though. While the server is figuring out the coordinates, the `geolat` and `geolng` attributes will temporarily be `-1024` in the server response. 
- `map_url` (optional)
  - **Valid values:** `url` identifier of the Map you want to immediately attach this Place to upon creation/update
- `description` (optional)
  - **Valid values:** Text string of maximum 65554 characters, supports **markdown** format
- `published` (optional)
  - **Description:** Whether the Place shows up in explore or not
  - **Valid values:** `true` or `false`
  - **Default:** `false`
- `comments_enabled` (optional)
  - **Description:** Enable comments or not
  - **Valid values:** `true` or `false`
  - **Default:** `true`
- `mails_enabled` (optional)
  - **Description:** Enable e-mail updates when there is activity in the Place (new comments)
  - **Valid values:** `true` or `false`
  - **Default:** `true`
- `phone_number` (optional)
  - **Valid values:** Text string of maximum 255 characters
- `email` (optional)
  - **Valid values:** E-mail address of maximum 255 characters
- `videos` (optional)
  - **Valid values:** Array of urls for embedded videos, these can also be direct links to websites with videos on them.
    - **Example:** 
    ```
    [ 
      "https://www.youtube.com/embed/zy41l5iYoBw", 
      "https://player.vimeo.com/video/192438480" 
    ]
    ```
- `links` (optional)
  - **Description:** These links can refer to your own website, or to any other social media platform you want to add
  - **Valid values:** Array of link objects
    - **Example:**
    ```
    [
      {
        "type" : "website",
        "url" : "http://my.site.com"
      },
      {
        "type" : "twitter",
        "url" : "https://twitter.com/myCompany"
      }
    ]
    ```
    - `url` (required)
      - **Valid values:** Valid url
    - `type` (optional)
      - **Valid values:** `website`, `twitter`, `facebook`, `instagram`, `linkedin` (types will be expanded upon)
- `personas` (optional)
  - **Valid values:** Array of persona objects
    - **Example:**
    ```
    [
      {
        "name": "Your name",
        "title": "Your company title"
      },
      {
        "name": "Your CTO's name",
        "title": "Company CTO"
      }
    ]
    ```
    - `name` (required)
      - **Valid values:** Text string of maximum 120 characters  
    - `title` (optional)
      - **Valid values:** Text string of maximum 255 characters
- `events` (optional)
  - **Valid values:** Array of event objects
    - **Example:**
    ```
    [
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
        "start" : "28-02-2017",
        "end": "14-03-2017"
      }
    ]
    ```
    - `name` (optional)
      - **Valid values:** Text string of maximum 120 characters
    - `start` (required)
      - **Valid values:** Date with format d-m-Y
    - `end` (optional)
      - **Valid values:** Date with format d-m-Y
    - `tstart` (required)
      - **Valid values:** Time with format hh:mm
    - `tend` (optional)
      - **Valid values:** Time with format hh:mm
    - `note` (optional)
      - **Valid values:** Text string of maximum 1023 characters
- `opening_hours` (optional)
  - **Valid values:** opening_hours Object  
    - **Example:**
    ```
    {
      "note": "Business opening hours",
      "hide_closed": true,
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
    ```
    - `note` (optional)
      - **Valid values:** Text string of maximum 1023 characters
    - `hide_closed` (optional)
      - **Valid values:** `true` or `false`
      - **Default:** `false`
    - `hours` (required)
      - **Valid values:** Hours object, you can have multiple Hours objects for the same day
        - `day` (required)
        - **Valid values:** 1-7, 1 being Monday, 7 being Sunday
        - `open` (required)
        - **Valid values:** Hour with format H:i
        - `close` (required)
        - **Valid values:** Hour with format H:i, after `open`
- `tags` (optional)
  - **Valid values:** Array of maximum 5 tags, each being maximum 25 characters long
    - **Example:**
    ```
    [ 
      "tag", 
      "your",
      "place" 
    ]
    ```
- `custom_url` (optional)
  - **Valid values:** String of 2-45 characters long, no spaces, only letters, numbers, _ and -
- `custom_marker` (optional)
  - **Valid values:** Id of the custom marker you want to add