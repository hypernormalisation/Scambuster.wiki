## Step 3: Configure your provider settings in settings.lua

The very short `settings.lua` file contains the configurable settings for your provider, and how it will be described to the user in-game.
As an example here is the file for the Golemagg Discord extension:

```lua
local _, t = ...
t.my_name = "Golemagg Discord Blocklist"
t.my_provider = "Golemagg Discord"
t.my_realm = "Golemagg"
t.my_description = "Cutpurse list of scammers curated by the Golemagg discord."
t.my_url = "https://discord.gg/golemagg"
```

The fields are explained in the example addon, and also below:
- `my_name`: the name of your list.
- `my_provider`: the name of the organisation providing the extension.
- `my_realm`: the name of your realm as the WoW API expects.
- `my_description`: a description of your organisation and the list you are providing.
- `my_url`: the url where people can find your organisation, usually your discord.

This very file is separate from your list data to allow for easier list automation with Discord bots etc.

Now your provider settings are configured, it's time to move onto [constructing and curating your list](Provider-info_Configuring-your-list).