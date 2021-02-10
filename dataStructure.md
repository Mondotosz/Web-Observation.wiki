# Data structure

## Users
Usernames cannot be changed and are unique until a cascading update/delete function is implemented

```json
{
  "ExampleUsername": {
    "creationDate": "08.02.2021",
    "password": "Pa$$w0rd",
    "email": "user@example.com"
  },
  "ExampleOtherUsername": {
    "creationDate": "10.02.2021",
    "password": "PaSSwoRD420",
    "email": "user2@example.com"
  }
}
```

## Posts
Ids are unique and not modifiable.

```json
{
    "PostIdHere":{
        "Owner": "ExampleUsername",
        "title": "This is a post",
        "description": "This is description",
        "coordinates": {
            "lon": "120.56",
            "lat": "98.43"
        },
        "pictures": [
            {
                "path": "PostIdHere-imga.png"
            },{
                "path": "PostIdHere-imgb.png"
            }
        ],
        "tags": ""
    }
}
```