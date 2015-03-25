### GET your workspaces:

`curl -u API_KEY: https://app.asana.com/api/1.0/users/me`

returns:

```json
{
  "data": {
    "id":28314439714220,
    "name":"David Ernst",
    ...,
    "workspaces":[
      {
        "id":1213745087037,
        "name":"Reactor Education Group"
      },
      {
        "id":498346170860,
        "name":"Personal Projects"
      }
    ]
  }
}
```

-------------------

### GET a list of projects:

`curl -u API_KEY: https://app.asana.com/api/1.0/workspaces/498346170860/projects`

returns:

```json
{
  "data":[
    {
      "id":29918323866102,
      "name":"testing asana API 1"
    },
    {
      "id":29918323866112,
      "name":"testing asana API 2"
    }
  ]
}
```

---------------------

### GET the tasks in a project:

`curl -u API_KEY: https://app.asana.com/api/1.0/projects/29918323866112/tasks`

returns:

```json
{
  "data":[
    {
      "id":29918323866114,
      "name":"heres a task"
    },
    {
      "id":29918323866116,
      "name":"and this task"
    },
    {
      "id":29918323866118,
      "name":"hello world"
    },
    {
      "id":29918323866120,
      "name":"and another task"
    },
    {
      "id":29918323866122,
      "name":"section header:"
    },
    {
      "id":29918323866124,
      "name":"and within the section header"
    },
    {
      "id":29918323866126,
      "name":"a second within the section header"
    },
    {
      "id":29918323866128,
      "name":"2ndSectionHeader:"
    },
    {
      "id":29918323866130,
      "name":"within the 2nd section header"
    }
  ]
}
```