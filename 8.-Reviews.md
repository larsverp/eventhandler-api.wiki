The `reviews` endpoint is used to list and create reviews.


### :book: Get reviews (get method)
The `get endpoints` do not use any body text.
- `/api/reviews` returns all reviews for all events. - **ADMIN ONLY**
- `/api/reviews/[event-id]` returns reviews from specific events. - **AUTHENTICATED USERS ONLY**
- `/api/reviews/check` returns all new reviews that have not been checked. - **ADMIN ONLY**

##### :x: Errors:
- `[]` - There are no reviews to show
- `404` - The specific event you're looking for doesn't exist.

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all/specific review(s).

<br>

### :pencil2: Create review (post method)
The `post endpoints` **require** all body data as described.
- `/api/reviews` returns the data added to the DB.
  - `event_id` (**required**, uuid, exists in event table) - The event ID
  - `title` (**required**, string, max:191) - The title of the review.
  - `rating` (**required**, integer, max:5) - The rating from 0-5.
  - `description` (string) - The actual review description.
  
##### :x: Errors:
- Error is only trown when body data is incorrect. Errors are in english like the example below.
```
{
    "message": "The given data was invalid.",
    "errors": {
        "event_id": [
            "The event_id does not exists"
        ],
    }
}
```

##### :heavy_check_mark: On succes:
`201 Created` - returns a JSON object with the created review data.

<br>

### :pencil: Approve reviews (post method)
The `post endpoints` does not require any body data.
- `/api/reviews/approve/{review-id}` returns the approved review. - **ADMIN ONLY**
  
##### :x: Errors:
- Errors are equal to the `create endpoint`
- **No error** will be thrown when the body is empty

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with the approved review data.

<br>

### :no_good: Remove reviews(delete method)
The `delete endpoint` does not require anything in the body.
- `/api/reviews/[review-id]` removes the review and returns it. - **ADMIN ONLY**
  
##### :x: Errors:
`404 Not found` - The requested review does not exist

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with the removed review.