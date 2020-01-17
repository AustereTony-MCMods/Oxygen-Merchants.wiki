# Oxygen: Merchants Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Merchants/blob/info/wiki/images/merchants_config.png)

Parameters:

  Server
  - "merchant_menu_operations_timeout_millis" - [int] - timeout of operations in the merchant menu in milliseconds

    The timeout is used to prevent unauthorized buying and selling operations (in case of modification of the client by intruders). The timeout is reset when the menu is opened using the command and comes after the time specified by this value. For operators timeout
    disabled.
  - "allow_ingame_profiles_management" [boolean] - permission to edit the profiles of merchants during the game
    