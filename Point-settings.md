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
The `put endpoints` does not require any body data. 
- `/api/pointsettings` returns all current settings.
The following fields and their expected value are available for changes:
```
'event_subscribe' => 'integer'
'event_unsubscribe' => 'integer'
'host_review_one_star' => 'integer'
'host_review_two_star' => 'integer'
'host_review_three_star' => 'integer'
'host_review_four_star' => 'integer'
'host_review_five_star' => 'integer'
'cat_review_one_star' => 'integer'
'cat_review_two_star' => 'integer'
'cat_review_three_star' => 'integer'
'cat_review_four_star' => 'integer'
'cat_review_five_star' => 'integer'
'tinder_like' => 'integer'
'tinder_dislike' => 'integer'
```

  
##### :x: Errors:
- Errors will only be thrown when the body data does not exist the changeable values
- **No error** will be thrown when the body is empty

##### :heavy_check_mark: On succes:
`200 OK` - returns a JSON object with all current point settings.