# Project goals

Project provides a microservice for managing scoreboards or rankings. The service exposes a REST API available for other services - in particular games, and a simple user interface created on top of it. The user interface is available only for completeness. API users are the main target.

The two main entities are users and games which are in many-to-many relationship.