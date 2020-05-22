The `pointsettings` endpoint is used to get and update the point settings.


### :book: Get settings (get method)
The `get endpoints` do not use any body text.
- `/api/pointsettings` returns all current settings.

##### :x: Errors:
There should be no errors on the get endpoint

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all settings.

<br>

### :pencil: update settings(put method)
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