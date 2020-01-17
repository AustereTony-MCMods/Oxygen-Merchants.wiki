# Oxygen: Merchants Commands

Module commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Server - Operators

**Open the management menu:** "/oxygenop merchants -management"

In the management menu, the creation and configuration of merchants profiles takes place.

**Open merchant menu:** "/oxygenop merchants -merchant-menu {target} {profile id}"

The command allows you to open the specified profile of the merchant ("profile id") for the specified player ("target"). As a pointer to a player can be used username or selector (players only, excluding @a). To get a merchant profile identifier, use the context option "Link Id to Chat" for the profile of the merchant in the management menu, the identifier will be added to the buffer of sent messages and you can get it by scrolling of a previously typed messages.