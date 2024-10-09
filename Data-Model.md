# Data model
## Ride
Name | Datatype
-- | --
cars | [Car]!
date | String!
emailMessage | String!
id | ID!

## Car
Name | Datatype
-- | --
driver | Driver!
driver_id | String
driver_name | String!
riders | [Rider]!

## Driver
Name | Datatype
-- | --
comment | String
email | String!
evening | String
morning | String
name | String!
phone | String
seats | String! (maybe change to Int!)
send_email | Boolean!
staying | String
uid | String

## Rider
Name | Datatype
-- | --
comment | String
email | String
evening | String
morning | String
name | String!
phone | String
pickup_location | String!
staying | String!
uid | String

## Sermon
Name | Datatype
-- | --
URI | String!
date | String!
id | ID!
passage | String!
speaker | String (maybe make required with !)
title | String (maybe make required with !)