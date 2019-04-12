## Role
the elixir app is responsible for managing the database and data flow to and from the other apps

## Sub-apps
the elixir app is an umbrella application, with 2 sub apps:
  - a `manager` app to manage the database, and handle business logic
  - a `phoenix` app to handle communication with the other apps

## manager app
the manager app controls the pgsql (probably) database, and is responsible for validating, deduplicating, and providing data to the phoenix app

## phoenix app
the phoenix app handles ingesting data from the python app, and providing data to the go and elm apps. it also serves the compiled elm app to the client.

## specifics
TODO