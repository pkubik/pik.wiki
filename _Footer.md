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

