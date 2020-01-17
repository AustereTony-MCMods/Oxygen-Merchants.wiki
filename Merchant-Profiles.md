# Merchant Profiles

Merchants module allows you to create as many merchants menus as you want and open them using the command (available for operators and console). The merchant’s menu is a named set of offers for the purchase and sale of items (merchant profile). As the currency, any virtual currency or items can be used.

### Creating a Profile

Creating a profile occurs in the management menu, which opens with the command "/oxygenop merchants -management" (only for operators). When creating a profile, you must specify its name - up to 24 characters, spaces can be used. The name does not have to be unique. After creating a profile, any changes must be confirmed using the "Save" button before closing the menu or previewing the merchant's menu. You can change the name, currency and add deals using the contextual options available when you click RMB on the profile name in the list.

When changing the currency for an item and adding a new offer, the items should be in your inventory. When creating a offer, you must specify the item, its amount, selling price (used when player buys item) and buy price (used when player sells item).

Possible offer configuration:

- Only selling (when player can only buy item)

Set the amount of the item, the selling price (second field) and set the buy price (third field) to 0.

- Only buy (when player can only sell item)

Set the amount of the item, the selling price (second field) to 0 and set the buy price (third field).

- Selling and buy

Set the amount of the item, the selling price (second field) and set the buy price (third field).

### Opening the Merchant Menu

To open the merchant’s menu (merchant’s profile) you need to use the command "/oxygenop merchants -merchant-menu {target} {profile id}". A command can be executed by an operator (permission level 2), a console, or a command block.

The target ("target") can be a player’s nickname or selector (only players, excluding @a).

To get a merchant profile identifier, use the context option "Link Id to Chat" for the profile of the merchant in the management menu, the identifier will be added to the buffer of sent messages and you can get it by scrolling of a previously typed messages.
