Welcome to the Scambuster wiki!

## Quick Links

- For installation innstructions see [Installation](User-info_Installation).
- For a list of Provider data addons see [List of Provider addons](List-of-provider-addons).

## About

Scambuster is an addon and a framework for dealing with scammers in-game. It works by running a set of scans on your in-game interactions with other players, and checking those players and their identifying information against a database which records previous incidents where players have committed scams.

Scambuster's database is populated by *Provider* addons, which are curated by organisations or *Providers* (usually realm discords), and detail incidents where players scammed other players in that community, complete with links to case discussions and evidence.

Once a provider addon is installed alongside Scambuster, the addon will read its scammer data and record identifying characteristics like Globally Unique Identifiers (GUIDs), names, factions, etc. It will then run in the background, carrying out configurable scans on your interactions with other players in-game.

When you encounter a scammer, the addon will alert you of this in several configurable ways, and allow you to broadcast the scammer's history and a link to the evidence against them online to your party or raid group.

## FAQ

### Why have separate provider addons?
Decoupling the list data from the central addon allows for a few advantages:
- users can only subscribe to scammer data that is relevant to them and their realm, which keeps the database size low and results in more efficient operation.
- decoupling the lists allows for improvements to be made to the framework more easily without interfering with the maintenance of scammer lists by providers.
- this results in fewer addon updates required for each user.
