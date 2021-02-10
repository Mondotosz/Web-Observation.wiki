# Structure de données

## Users
Les noms d'utilisateurs ne peuvent pas être changés et sont uniques tant qu'une fonction delete/update en cascade n'est pas implémentée.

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
Les ids de posts sont uniques et non modifiables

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