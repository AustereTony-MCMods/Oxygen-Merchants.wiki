# Merchant Profiles

Merchants module allows you to create as many merchants menus as you want and open them using the command (available for operators and console). The merchant’s menu is a named set of offers for the purchase and sale of items (merchant profile). As the currency, any virtual currency or items can be used.

### Creating a Profile

**_ver. 0.10_**

Creating a profile occurs in the management menu, which opens with the command "/oxygenop merchants -management" (only for operators). When creating a profile, you must specify its name - up to 24 characters, spaces can be used. The name does not have to be unique. After creating a profile, any changes must be confirmed using the "Save" button before closing the menu or previewing the merchant's menu. You can change the name, currency and add deals using the contextual options available when you click RMB on the profile name in the list.

When changing the currency for an item and adding a new offer, the items should be in your inventory. When creating a offer, you must specify the item, its amount, selling price (used when player buys item) and buy price (used when player sells item).

Possible offer configuration:

- Only selling (when player can only buy item)

Set the amount of the item, the selling price (second field) and set the buy price (third field) to 0.

- Only buy (when player can only sell item)

Set the amount of the item, the selling price (second field) to 0 and set the buy price (third field).

- Selling and buy

Set the amount of the item, the selling price (second field) and set the buy price (third field).

**_ver. 0.11_**

Merchant profiles are stored in the ".minecraft/config/oxygen/data/server/merchants/" folder in separate JSON files. Creating and configuring profiles is possible manually or using commands available to operators.

File example:

![](https://github.com/AustereTony-MCMods/Oxygen-Merchants/blob/info/wiki/images/merchant_profile_file_structure.png)

After creating a new profile or editing an existing one, save the changes with the command "/oxygenop merchants -profile -save {profile id}".

**Create Profile**

"/oxygenop merchants -profile -create {profile id} {file name} {display name}"

Arguments:

- "profile id"

A java long number (0 - 9,223,372,036,854,775,807). The identifier must be unique.

- "file name"

The name of the file (single word) in which this profile will be stored. The file will be created only when the profile is saved with the command "/oxygenop merchants -profile -save {profile id}".

- "display name"

Merchant profile name displayed in the menu. May consist of several words (total length up to 24 characters).

Example command: "/oxygenop merchants -profile -create 100 merchant_inn_keeper Inn Keeper".

By default, profiles use the virtual currency "oxygen coins [index 0]".

**Display Name Change**

"/oxygenop merchants -profile -set-name {profile id} {display name}"

Arguments:

- "profile id"

ID of the profile.

- "display name"

A new merchant profile display name may consist of several words.

Example command: "/oxygenop merchants -profile -set-name 100 Old Inn Keeper".

**Change Profile Currency**

"/oxygenop merchants -profile -set-currency {profile id}" - set the itemin the hand as the currency

Only a player with an item in main hand can execute a command.

"/oxygenop merchants -profile -set-currency {profile id} {currency index}" - set the virtual currency with the corresponding index as profile currency

Arguments:

- "profile id"

ID of the profile.

- "currency index"

Virtual currency index.

Example command: "/oxygenop merchants -profile -set-currency 100 0" - setting the virtual currency "coins" as the  profile currency.

**New Offer Creation**

"/oxygenop merchants -profile -add-offer {profile id} {offer id} {item amount} {buy cost} {selling cost}"

Only a player with an item in main hand can execute a command.

Arguments:

- "profile id"

ID of the profile.

- "offer id"

A java long number (0 - 9,223,372,036,854,775,807). Transaction identifiers must be unique within the single profile.

- "item amount"

A java int number (0 - 32,767). The quantity of the item bought/sold in one operation.

- "buy cost"

A java long number (0 - 9,223,372,036,854,775,807). Item cost (player buys).

- "selling cost"

A java long type number (0 - 9,223,372,036,854,775,807). Item cost (merchant buys).

Example command: "/oxygenop merchants -profile -add-offer 100 10 1 30 0".

**Offer Deletion**

"/oxygenop merchants -profile -remove-offer {profile id} {offer id}"

Arguments:

- "profile id"

ID of the profile.

- "offer id"

ID of the offer to be deleted.

Example command: "/oxygenop merchants -profile -remove-offer 100 10".

**Saving Profile Changes**

"/oxygenop merchants -profile -save {profile id}"

Arguments:

- "profile id"

Profile ID.

Example command: "/oxygenop merchants -profile -save 100".

**Profile Deletion**

"/oxygenop merchants -profile -remove {profile id}"

The profile data file will also be deleted. Saving changes after this operation is not required.

Arguments:

- "profile id"

ID of the profile to delete.

Example command: "/oxygenop merchants -profile -remove 100".

### Opening the Merchant Menu

**_ver. 0.10_**

To open the merchant’s menu (merchant’s profile) you need to use the command "/oxygenop merchants -merchant-menu {target} {profile id}". A command can be executed by an operator (permission level 2), a console, or a command block.

The target ("target") can be a player’s nickname or selector (only players, excluding @a).

To get a merchant profile identifier, use the context option "Link Id to Chat" for the profile of the merchant in the management menu, the identifier will be added to the buffer of sent messages and you can get it by scrolling of a previously typed messages.

**_ver. 0.11_**

To open the merchant’s menu (merchant’s profile) you need to use the command "/oxygenop merchants -open-menu {target} {profile id} {debug flag}". A command can be executed by an operator (permission level 2), a console, or a command block.

The target ("target") can be a player’s nickname or selector (only players, excluding @a).

Profile identifier is persistent id specified on profile creation. 

Use debug flag "true" to display additional data in the merchant menu.