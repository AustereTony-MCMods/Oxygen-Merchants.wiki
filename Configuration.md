**_Project is in very early state, so if you have any problems - open an issue._**

To make merchant, you need to do next: 
* Create merchant profile
* Bind profile to entity

All configuration available via special menu, type "/merchants management" to open it. Menu available for every operator on server. You can disable menu, just set "allow_ingame_management" to "false" in "merchants.json"
file in configuration folder.

### Merchant Profile Creation

Open management menu. Profile creation happens on its default section - "Merchants Profiles Management". All existing data will be synchronized with you on menu open, but you able to force download by pressing "download" button.

Press "create" button. In appeared window enter profile name, it will be displayed in trading menu as title. Profile name can be only 20 symbols long and contain any symbols. Press "confirm" to create profile.

Now click it, all information should appear on the right. By default all new profiles using Oxygen currency ("gold"). To change currency just right click profile name and choose "Edit Currency" option. To set currency to Oxygen "gold" click "use currency" checkbox. If you want merchant profile use some item, click on it in items list (you need to have required items in inventory). Press "confirm" to change currency. To save changes you must use "save" option and sync changes with the server.

To add new offer use "New Offer" option, then choose item and type required values - amount and cost. You can enable selling items to merchant by clicking "enable selling" checkbox, also you need to specify selling cost. Press "confirm" to create offer. If you need to edit existing offer, right click offer and choose "Edit" option. After making any changes to merchant profile don't forget to save it.

You can preview trading menu with "open" option, but you need to save changes first. This menu is fully functional.

### Binding Entity

Any entity creature (animals, hostile mobs, villagers, etc.) can be bound to provide players access to trading menu.
One merchant profile can be bound to multiple entities.

To bind entity point crosshair on it and open management menu. Then open "Bound Entities Manangement" page (right upper corner, second icon) and press "create" button. You need to specify entity name, "profession" (will be displayed in interaction overlay) and choose merchant profile. After pressing "confirm" you should be able to interact with entity and open trading menu.

If entity will die, its menu text color will be changed to red. If merchant profile will be removed, all related entities will chahge menu text color to yellow.