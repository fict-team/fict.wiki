## Polls

**GET:** /api/polls

Response:

```js
{
  "polls": [
    {
      "id": "$id",
      "title": "$title",
      /*
        Description is optional.
        Can be null or empty.
      */
      "description": "$description",
      "totalVotes": $totalVotes,
      "options": [
        {
          "title": "$title",
          "votes": $votes
        },
        ...
      ],
      /*
        If user is authorized and voted in this poll, this will show their choice.
        Otherwise it will be null.
      */
      "vote": "$user_vote"
    },
    ...
  ]
}
```

***

**POST:** /api/create

**Authorization is required**

Payload:

```js
{
  "title": "$title",
  /*
    Description is optional.
    Can be null or empty.
  */
  "description": "$description",
  /*
    Must contain at least 2 options.
  */
  "options": ["$option_1", "$option_2", ...]
}
```
Response: STATUS 200

***

**POST:** /api/delete

**Authorization is required**

Payload:

```js
{
  /*
    This is an ID that is provided by /api/polls request.
  */
  "id": "$id"
}
```
Response: STATUS 200