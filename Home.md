Mod allows to create convinient trading menu and bind it to any entity (inherited from EntityLiving) (operators only).
Trading menu allows players to buy and sell items. Oxygen currency or any item can be used as currency in this menus.

_This is for both server and client._

Features
-----

Mod consists of two parts: merchant profiles creation and binding entity to profile (for operators). Players can sell and buy items via merchant menu, opened by bound entity interaction.

So there are features gained by this system:

* Independent merchant profiles

You can create as many profiles as you want. All profiles has it own name, offers list and currency, you able to edit it anytime. It is possible to allow players sell items to merchants (only available for items in stock). Profile can be bound to multiple entities and any changes to it will affect all bound entities.

* Independent entities

All bound entity is unique reference to merchant profile. It has own name, "profession" (just additional info) and bound merchant profile - all of it can be edited anytime.

Management available via special operators menu, it can be opened with chat command "/merchants management". 

Mod features can be configured with "merchants.json" file located in ".../config/oxygen/" directory (will be created after first game start).

Navigation
-----
[Mod Configuration](https://github.com/AustereTony-MCMods/Oxygen-Merchants/wiki/Management)

Technical Information
-----

All mod data saved in "<game folder>/oxygen/" folder, data unique for every world and player. For each created world in its folder will be created "worldid.txt" file with world identifier, used by Oxygen to link world data and world itself.
