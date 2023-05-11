# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

By default, supabase-kt uses [multiplatform-settings](https://github.com/russhwolf/multiplatform-settings) for session
saving and uses their default settings location e.g. on Android **PreferenceManager.getDefaultSharedPreferences()**

You can either change the Settings implementation (see example below) or **implement the interface SessionManager yourself** and pass it in the config

See [multiplatform-settings](https://github.com/russhwolf/multiplatform-settings) for settings implementations.

Example on desktop:

```kotlin
install(GoTrue) {
    sessionManager = SettingsSessionManager(PreferencesSettings(Preferences.userRoot().node("custom_name")))
}
```