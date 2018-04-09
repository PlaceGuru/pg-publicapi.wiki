This is the complete structure for a Collection, excluding images.  
Only 1 field is required (`name`), and is only required when creating a new Collection.

This is basically the *model* used when creating or updating Collections.

- `name` (required)
  - **Valid values:** Text string of maximum 45 characters
- `description` (optional)
  - **Valid values:** Text string of maximum 65554 characters, supports **markdown** format
- `published` (optional)
  - **Description:** Whether the Collection shows up in explore or not
  - **Valid values:** `true` or `false`
  - **Default:** `false`
- `comments_enabled` (optional)
  - **Description:** Enable comments or not
  - **Valid values:** `true` or `false`
  - **Default:** `true`
- `mails_enabled` (optional)
  - **Description:** Enable e-mail updates when there is activity in the Collection (new comments)
  - **Valid values:** `true` or `false`
  - **Default:** `true`
- `tags` (optional)
  - **Valid values:** Array of maximum 5 tags, each being maximum 25 characters long
    - **Example:**
    ```
    [ 
      "tag", 
      "your",
      "collection" 
    ]
    ```
- `custom_url` (optional)
  - **Valid values:** String of 2-45 characters long, no spaces, only letters, numbers, _ and -