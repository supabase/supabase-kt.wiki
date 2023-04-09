Creating custom plugins can be achieved by implementing the `SupabasePlugin` interface, and the `SupabasePluginProvider` in the companion object.

Example:

```kotlin
class MyPlugin(private val config: MyPlugin.Config): SupabasePlugin {

    fun doSomethingCool() {
        println("something cool")
    }
    
    data class Config(var someSetting: Boolean = false)

    companion object : SupabasePluginProvider<Config, MyPlugin> {

        override val key = "myplugin" //this key is used to identify the plugin when retrieving it

        override fun createConfig(init: Config.() -> Unit): Config {
            //used to create the configuration object for the plugin
            return Config().apply(init)
        }

        override fun setup(builder: SupabaseClientBuilder, config: Config) {
            //modify the supabase client builder
        }

        override fun create(supabaseClient: SupabaseClient, config: Config): MyPlugin {
            //modify the supabase client and return the final plugin instance
            return MyPlugin(config)
        }

    }

}
```

Then create an easy to call extension property for accessing the plugin:

```kotlin
val SupabaseClient.myplugin get() = pluginManager.getPlugin(MyPlugin)
```

Then you can install it:

```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    install(MyPlugin) {
        someSetting = true
    }
}
```
