# Users

### GET api/users

```json
{
  "users": [
    {
      "_id": "58784578e1cccd0927224097",
      "first_name": "Alfonz",
      "last_name": "Montelibano",
      "age": 20,
      "username": "alfonz",
      "email": "alfonz@alfonz.com",
      "position": "Dev",
      "__v": 0,
      "attendance": [
        {
          "_id": "58784578e1cccd092722409a",
          "clock_in": "2005-01-30T00:00:00.000Z",
          "clock_out": null
        },
        {
          "_id": "58784578e1cccd0927224099",
          "clock_in": "2016-01-30T00:00:00.000Z",
          "clock_out": "2016-01-30T00:00:00.000Z"
        },
        {
          "_id": "58784578e1cccd0927224098",
          "clock_in": "2016-01-30T00:00:00.000Z",
          "clock_out": "2016-01-30T00:00:00.000Z"
        }
      ],
      "birthdate": "2016-01-30T00:00:00.000Z"
    },
    {
      "_id": "58784578e1cccd092722409b",
      "first_name": "Davy",
      "last_name": "Bolivar",
      "age": 20,
      "username": "davy",
      "email": "davy@davy.com",
      "position": "Dev",
      "__v": 0,
      "attendance": [
        {
          "_id": "58784578e1cccd092722409e",
          "clock_in": "2016-01-30T00:00:00.000Z",
          "clock_out": "2016-01-30T00:00:00.000Z"
        },
        {
          "_id": "58784578e1cccd092722409d",
          "clock_in": "2016-01-30T00:00:00.000Z",
          "clock_out": "2016-01-30T00:00:00.000Z"
        },
        {
          "_id": "58784578e1cccd092722409c",
          "clock_in": "2016-01-30T00:00:00.000Z",
          "clock_out": "2016-01-30T00:00:00.000Z"
        }
      ],
      "birthdate": "2016-01-30T00:00:00.000Z"
    },
  ]
}
```

### GET api/users/:username
```json
{
  "_id": "58784578e1cccd0927224097",
  "first_name": "Alfonz",
  "last_name": "Montelibano",
  "age": 20,
  "username": "alfonz",
  "email": "alfonz@alfonz.com",
  "position": "Dev",
  "__v": 0,
  "attendance": [
    {
      "_id": "58784578e1cccd092722409a",
      "clock_in": "2005-01-30T00:00:00.000Z",
      "clock_out": null
    },
    {
      "_id": "58784578e1cccd0927224099",
      "clock_in": "2016-01-30T00:00:00.000Z",
      "clock_out": "2016-01-30T00:00:00.000Z"
    },
    {
      "_id": "58784578e1cccd0927224098",
      "clock_in": "2016-01-30T00:00:00.000Z",
      "clock_out": "2016-01-30T00:00:00.000Z"
    }
  ],
  "birthdate": "2016-01-30T00:00:00.000Z"
}
```

### POST api/users

Create a new user. Returns created user.

### PUT api/users/:username

Edit a user. Returns updated user.

### DELETE api/users/:username

Delete a user. Returns deleted user.

# Attendance

Schema:

```json
{
  "_id": "58784578e1cccd092722409a",
  "clock_in": "2005-01-30T00:00:00.000Z",
  "clock_out": null
}
```

### GET api/users/:username/attendance

```json
[
  {
    "_id": "58784578e1cccd092722409a",
    "clock_in": "2005-01-30T00:00:00.000Z",
    "clock_out": null
  },
  {
    "_id": "58784578e1cccd0927224099",
    "clock_in": "2016-01-30T00:00:00.000Z",
    "clock_out": "2016-01-30T00:00:00.000Z"
  },
  {
    "_id": "58784578e1cccd0927224098",
    "clock_in": "2016-01-30T00:00:00.000Z",
    "clock_out": "2016-01-30T00:00:00.000Z"
  }
]
```

### GET api/users/:username/attendance/:attendanceid

Returns single attendance by ID

### POST api/users/:username/attendance

Create new attendance for user

### PUT api/users/:username/attendance/:attendanceid

Edit single attendance of user by attendance ID. Returns edited attendance.

Include the current `clock_in` and `clock_out` fields in the request. They will be set to `null` if not included.

### DELETE api/users/:username/attendance/:attendanceid

Delete single attendance by attendance ID. Returns updated user.