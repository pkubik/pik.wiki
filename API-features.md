# API features

## Overall information
This is a REST API which is communicating using JSON structures.

## Storing
1. Game sessions statistics - players and their scores
2. Game specific **tags**
2. Association of players and game specific **tags**

**Tags** can be used to implement various game achievement for given players. The most basic example could be of course an achievement system implemented by many services. Other less obvious example would be a representation of a game progress by defining tags connected with checkpoints or game levels.

## Reporting
1. Overall player ranging for each game
2. Games played by a given player
3. List of tags acquired by a given player for given game
4. Numbers of players who have acquired each tag in given game

## Future improvement ideas
Weighted **tags** - numerical instead of binary association. Allows to store arbitrary parameters about player interaction - for example to implement *game progress* as a single **tag** representing the completion percentage.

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

