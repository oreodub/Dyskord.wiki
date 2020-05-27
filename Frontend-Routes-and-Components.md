* Root
    * App
        * NavBar
        * (Main Component Goes Here)

The following routes are defined in App and will render components

* /
    * Splash
* /login
    * sessionForm
* /signup
    * sessionForm
* /servers
    * ServerIndex
* /servers/:id
    * ServerForm
* /servers/new (or as a modal)
    * ServerForm
* /servers/:id/channels
    * ChannelIndex
* /servers/:server_id/channels/:id
    * ChannelShow
* /servers/:server_id/channels/new (or as a modal)
    * ChannelForm
* /users (or as a modal)
    * UsersIndex