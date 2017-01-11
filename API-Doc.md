# Users

### GET api/users

```json
{
	"users": [
		{
			"_id": 1923812739812,
			"first_name": "Davy",
			"last_name": "Davy",
			"username": "davyb",
			"age": 23,
			"email": "davy@davy.com",
			"mobile": 81232112321,
			"position": "Dev",
			"date_started": "2016-12-30",
			"date_end": null,
			"birthdate": "2016-01-30",
		},
	]
}
```

### GET api/users/:id
```
{
	"_id": 1923812739812,
	"first_name": "Davy",
	"last_name": "Davy",
	"username": "davyb",
	"age": 23,
	"email": "davy@davy.com",
	"mobile": 81232112321,
	"position": "Dev",
	"date_started": "2016-12-30",
	"date_end": null,
	"birthdate": "2016-01-30",
}
```

### POST api/users

Create a new user. Returns created user.

### PUT api/users/:id

Edit a user. Returns updated user.

### DELETE api/users/:id

Delete a user. Returns deleted user.