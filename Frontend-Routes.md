# Frontend Routes
Components are laid out in the following manner:
* `Root`
  * `App`
    * `NavBar` - will only display on splash
    * (main component goes here)
    * `Footer` - will only display on splash
***
The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/register`
  * `SessionForm`
* `/channels/@me`
  * `ServerIndex`
  * `DirectMessagesComponent`
  * `UsersIndex`
* `/channels/:serverId/:channelId`
  * `ServerIndex`
  * `ChannelsIndex`
  * `MessagesIndex`
  * `UsersIndex`


