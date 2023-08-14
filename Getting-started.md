## onEnable() options
To begin using the API you will need to add this to your onEnable() method `LuaCore.setPlugin(this);`, This is used in the API for various things.
NOTE setPlugin is required for the core to work
### Optional options
`registerItemEvents()` -> You should only have 1 plugin on the server that uses this option, It is used to make the `ItemBuilder#setUsable(boolean)` function.
`setVerbose(boolean)` -> Used for getting extra debug messages


## Loading resources
Once you have your onEnable options setup, you should load all required resource folders (Auto loads sub folders)
all resources loaded by this API need to be in a sub folder due to the loading method.
example usage `LuaManager.loadResourceFolder("foo");`


## Calling lua scripts
You can call lua scripts in many ways refer to the [LuaManager docs](https://docs.selenadevelopment.com/luacore/dev/selena/luacore/utils/lua/LuaManager.html) 
Example event call using [runEvent(script, player, event)](https://docs.selenadevelopment.com/luacore/dev/selena/luacore/utils/lua/LuaManager.html#runEvent(java.lang.String,org.bukkit.entity.Player,org.bukkit.event.Event))
```java
    @EventHandler
    public void blockPlace(BlockPlaceEvent event) {
        LuaManager.runEvent("test/Test.lua", event.getPlayer(), event);
    }
```


