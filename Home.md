# Project goals

Project provides a microservice for managing scoreboards or rankings. The service exposes a REST API available for other services - in particular games, and a simple user interface created on top of it. The user interface is available only for completeness. API users are the main target.

The two main entities are players and games which are in many-to-many relationship. The service stores information about their interactions (e.g. player score in particular game session or ranking of players in particular game session), and provides various overviews.

An example use case would involve a game distribution platform like [Steam](www.steampowered.com), [Origin](www.origin.com) or [Kongregate](www.kongregate.com) (both already has such services) which have a proper mechanisms to integrate into games and extract interesting data.