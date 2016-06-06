# API usage

The sample instance is available at [http://pik-project.herokuapp.com/](http://pik-project.herokuapp.com/). **POST** request should contain a message body of type *application/json*.

## GET
**/user** - returns a list of registered users

## POST
**/user** - registers a new user by specifying a dictionary with fields *id* and *name*
```
{"id":"test_id","name":"test_password"}
```

#Game management API

In last release we added functionality of managing games from REST endpoints.

## GET
**/game/all** - returns list of all games added to the system

## POST

**/game/add** - registers new game in the system by adding game with its achievements

    { "id" : "game_id",
     "name" : "Game name",
     "description" : "Game description",
     "achievements" :
     [
      {"id":"achievement_id", "name":"Achievement name", "description":"Achievement description"}
     ]
     }

