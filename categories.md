The `categories` endpoint is used to assign and get event categories.


### :book: Get categories (get method)
The `get endpoints` do not use any body text.
- `/api/categories` returns all categories.
- `/api/categories/event/{event-id}` returns categories from specific events.
- `/api/categories/{category-id}` returns a specific category.

##### :x: Errors:
- `[]` - There are no categories to show
- `404` - The specific category you're looking for doesn't exist.

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all/specific categories.

<br>

### :pencil2: Create category(post method)
The `post category` **require** all body data as described.
- `/api/categories` returns the data added to the DB. - **ADMIN ONLY**
  - `name` (**required**, string, max:191) - The name of the category
  - `thumbnail` (**required**, string, max:191) - The thumbnail used in the tinder function.
  - `description` (string) - The description.
  
##### :x: Errors:
- Error is only trown when body data is incorrect. Errors are in english like the example below.
```
{
    "message": "The given data was invalid.",
    "errors": {
         "thumbnail": [
            "The thumbnail is not a valid URL."
        ],
    }
}
```

##### :heavy_check_mark: On succes:
`201 Created` - returns a JSON object with the created category data.

<br>

### :pencil: update category (put method)
The `put endpoints` does not require all body data. Only add the fields you want to change. (Fields are the same as the post request)
- `/api/categories/[category-id]` returns the changed category. - **ADMIN ONLY**
  
##### :x: Errors:
- Errors are equal to the `create endpoint`
- **No error** will be thrown when the body is empty

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with the category.

<br>

### :no_good: Remove category(delete method)
The `delete endpoint` does not require anything in the body.
- `/api/categories/[category-id]` removes the category and returns it. - **ADMIN ONLY**
  
##### :x: Errors:
`404 Not found` - The requested category does not exist

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with the removed category.

<br>

### 😃 Follow categories(post method)
The `post endpoints` **require** all body data as described.
- `/api/categories/follow` returns the data added to the DB.
  - `category_id` (**required**, uuid, exists in category table) - The category_id from the category you want to follow.
  
##### :x: Errors:
- Error is only thrown when the user is unauthenticated or the category doesn't exist.

##### :heavy_check_mark: On succes:
`201 Created` - returns a JSON object with the followed category data.

<br>

### 😞 Unfollow categories(delete method)
The `delete endpoints` does not require any body data.
- `/api/categories/unfollow/{category_id}` returns the unfollowed category data.
  
##### :x: Errors:
- Error is only thrown when the user is unauthenticated or the category doesn't exist.

##### :heavy_check_mark: On succes:
`201 Created` - returns a JSON object with the unfollowed category data.

<br>

### 🧑‍🤝‍🧑 Get Categories followers (get method)
The `get endpoints` does not require any body data.
- `/api/categories/followers/{category_id}` returns the total followers of that category.
  
##### :x: Errors:
- Error is only thrown when the user is unauthenticated or the category doesn't exist.

##### :heavy_check_mark: On succes:
`201 Created` - returns a JSON object with the total category followers.

<br>