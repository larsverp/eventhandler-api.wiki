# Eventhandler API :lock:
API used to communicate between application and database. Built for RockStars IT.

The API is reachable via ``https://eventhandler-api.herokuapp.com/api/{endpoint}``. **The returned data is always in JSON format.**

:rotating_light:If an endpoint requires data in the body, this is shown underneath the endpoint.:rotating_light:

`{name of what to insert here}` means, insert something here. Don't copy the `{}` along!

## Current endpoints:
- `/users/login` **(Only Post)** [click here](https://github.com/larsverp/eventhandler-api/wiki/Authentication)
- `/events` **(Get, Post and Put)** [click here](https://github.com/larsverp/eventhandler-api/wiki/Events)