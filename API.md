## Users

**GET:** /api/users

**Authorization is required**

**Required permissions:** MANAGE_USERS

Query:
```js
{
  /*
    Optional.
    Filter by id.
  */
  "id": "$user_id",
}
```

Response:

```js
{
  "users": [
    {
      "id": $user_id,
      "permissions": $permissions,
      /*
        All fields below this comment are optional.
        Can be null or empty.
      */
      "elderGroup": "$elderGroup",
      "name": "$name",
      "username": "$username",
      "description": "$description"
    },
    ...
  ]
}
```

***

**POST:** /api/users/permissions

**Authorization is required**

**Required permissions:** MANAGE_USERS

Payload:

```js
{
  "id": $user_id,
  "permissions": $permissions
}
```

Response: STATUS 200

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

**POST:** /api/polls/create

**Authorization is required**

**Required permissions:** MANAGE_POLLS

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

**POST:** /api/polls/delete

**Authorization is required**

**Required permissions:** MANAGE_POLLS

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

## News

**GET:** /api/news

Query:
```js
{
  /*
    Optional.
    It will return only news that have matching titles or descriptions.
  */
  "search": "$search_query",
  /*
    Optional.
    Default: "desc"
    Sorting type (by date): descending or ascending
  */
  "sort": "desc" || "asc",
  /*
    Optional.
    Default: 0
    Offset that can be used for pagination.
    start = current_page * news_per_page
  */
  "start" $start,
  /*
    Optional.
    Default: 10
    Amount of news posts to query.
  */
  "limit": $limit
}
```

Response:

```js
{
  "news": [
    {
      "id": "$id",
      "title": "$title",
      "content": "$markdown_content",
      "date": "$date",
    },
    ...
  ]
}
```

***

**POST:** api/news/create

**Authorization is required**

**Required permissions:** MANAGE_NEWS

Payload:

```js
{
  "title": "$title",
  "content": "$markdown_content"
}
```
Response: STATUS 200

***

**POST:** api/news/delete

**Authorization is required**

**Required permissions:** MANAGE_NEWS

Payload:

```js
{
  /*
    This is an ID that is provided by /api/news request.
  */
  "id": "$id"
}
```
Response: STATUS 200

## Schedule

**GET:** api/schedule

Query:
```js
{
  "group": "$group",
}
```

Response:

```js
{
  "currentWeek": "$currentWeek",
  "weeks": [
    [
      /*
        Lessons are ordered by their time.
        Missing lessons are nulls.
        For example, if first lesson of the first week is missing, weeks[0][0] will be null.
      */
      {
        "title": "$lesson_title",
        "teacher": "$teacher",
        "classroom": "$classroom"
      }
    ],
    ...
  ]
}
```

***

**GET:** api/schedule/groups

Query:
```js
{
  /*
    Optional.
    It will return only groups that have matching titles.
  */
  "search": "$search_query",
}
```

Response:

```js
{
  "groups": ["$group_1", "$group_2", ...]
}
```