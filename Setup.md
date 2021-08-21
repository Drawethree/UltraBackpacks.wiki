# Installing plugin to your server:
1. Download **latest version** of UltraBackpacks
1. Download **[helper](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar)** and **Vault** plugins, as they are **required** as dependencies. You can optionally download/purchase **UltraPrisonCore** for the best prison experience. Also, don't worry about **helper** plugin, its just a library :)
1. Extract **UltraBackpacks-X.X.X.jar** to _/plugins_ folder of your Minecraft Server
1. **Restart/Reload** the server

* _Note: Java 8 and above is required_

# Setting up the plugin:
* _Note: Most of the setup is done via configuration files. You do not even need to setup anything if you do not want, after installing the plugin will be working, but with default settings._

1. Please setup the worlds, in which the plugin should work in **auto-pickup** section of config.yml. Default is just "world".
1. Please setup which blocks should work with the plugin and be sellable in **sellable-items** section of config.yml. There are plenty already set to make your life easier.
1. If you wish to support **Fortune** enchantment on specific blocks, you can set them up in **fortune-blocks** section of config.yml. There are plenty already set to make your life easier once again.
1. Edit the **messages** and **GUIS** to your liking. Everything is configurable in config.yml **enchant_gui** sections.

 