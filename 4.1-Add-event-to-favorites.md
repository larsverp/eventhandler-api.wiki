The `favorites` endpoint is used for adding events to the favorite list.

**ALL REQUEST HAVE TO BE AUTHENTICATED, OTHERWISE THE API DOESN'T KNOW WHAT USER IT'S TALKING TO**

### :book: Get the favorites (get method)
The `get endpoints` do not use any body text.
- `/api/favorites` returns all events listed in the favorites from the authenticated user.

##### :x: Errors:
- `[]` - There are no favorites to show

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all events on the favorites list.

<br>

### :pencil2: Add event to favorites (post method)
Send a `post` request to `/api/favorites` with this in the body:
- `event_id` (**Required**, uuid, exists in event table, not on the favorites list yet)

##### :x: Errors:
If the event doesn't exist you will receive a `422 Unprocessable Entity` status and this JSON response:
```
{
    "message": "The given data was invalid.",
    "errors": {
        "event_id": [
            "The selected event id is invalid."
        ]
    }
}
```

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all events on the favorites list.

<br>

### :no_good: Remove favorites from list(delete method)
The `delete endpoint` does not require anything in the body.
- `/api/favorites/[id]` removes the event from the list and returns the event_id
  
##### :x: Errors:
`404 Not found` - The requested event does not exist

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with the removed event_id.