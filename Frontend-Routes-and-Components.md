* `Root`
    * `App`
        * `NavBar`
        * (Main Component Goes Here)

The following routes are defined in `App` and will render components

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`

* `/servers`
    * `ServerIndex`
* `/servers/:id`
    * `ServerShow`

* `/servers/:id/channels`
    * `ChannelIndex`

    * `/servers/:server_id/channels/:id`
          * `ChannelShow`

# Modals #
* `ServerForm`
* `ChannelForm`
* `UsersShow`