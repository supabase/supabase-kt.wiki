# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

#### Login with email/phone and password

```kotlin
supabaseClient.gotrue.loginWith(Email) {
    email = "example@email.com"
    password = "12345"
}
//with phone:
supabaseClient.gotrue.loginWith(Phone) {
    phone = "123456789"
    password = "12345"
}
println(supabaseClient.gotrue.currentAccessTokenOrNull())
```

<details><summary>OAuth on Desktop</summary>
<p>

<b> To add OAuth support, add this link to the redirect urls in supabase </b>
![desktop_supabase](https://user-images.githubusercontent.com/26686035/196949231-d1ba2a23-4848-49de-8320-674a35ec701e.png)

```kotlin
suspend fun main() {
    val client = createSupabaseClient(
        supabaseUrl = System.getenv("SUPABASE_URL"),
        supabaseKey = System.getenv("SUPABASE_KEY")
    ) {

        install(GoTrue) {
            //as of 0.8.0
            timeout = 50.seconds
            htmlTitle = "Supabase"
            htmlText = "Logged in. You may continue in the app."
        }
    }
    client.gotrue.loginWith(Discord)
}
```

</p>
</details>

<details><summary>OAuth on Android</summary>

<p>
 <b> When you set the deep link scheme and host in the supabase deeplink plugin and in the android manifest you have to remember to set the additional redirect url in the subabase auth settings. E.g. if you have supabase as your scheme and login as your host set this to the additional redirect url: </b>

![img](https://user-images.githubusercontent.com/26686035/196949309-125c664d-1e8c-42b0-a6b3-f1505ff49065.png)
</p>

<blockquote>

<details><summary>MainActivity</summary>

<p>

```kotlin
class MainActivity : AppCompatActivity() {

    val supabaseClient = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {

        supabaseUrl = "your supabase url"
        supabaseKey = "your supabase key"

        install(GoTrue) {
            scheme = "supacompose"
            host = "login"
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        supabaseClient.handleDeeplinks(intent) //without this no deeplinks will get recognized
        //somewhere in an onClick callback:
        supabaseClient.loginWith(Google) //this should go in a viewmodel
    }

}
```

</p>
</details>

<details><summary>AndroidManifest</summary>
<p>

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="io.supabase.android">

    <uses-permission android:name="android.permission.INTERNET"/>

    <application
            android:allowBackup="false"
            android:supportsRtl="true"
            android:theme="@style/Theme.AppCompat.Light.NoActionBar">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
                <action android:name="android.intent.action.VIEW"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="android.intent.category.BROWSABLE"/>
                <!-- This is important for deeplinks. -->
                <data android:scheme="supabase"
                      android:host="login"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```

</p>
</details>

</blockquote>

</details>

<details><summary>OAuth on IOS</summary>

*TODO* (see [PR](https://github.com/supabase-community/supabase-kt/pull/53) for now)

</details>

<details><summary>OAuth on Web</summary>

<p>

```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    supabaseUrl = ""
    supabaseKey = ""

    install(GoTrue)
}

//somewhere in an onClick callback:
client.gotrue.loginWith(Discord)
```

</p>

</details>

#### Listen to session changes

To listen to session changes, you can use the `sessionStatus` flow. This flow will emit a new value every time the session changes.

`sessionStatus` can be of type
- SessionStatus.NotAuthenticated
- SessionStatus.Authenticated(session)
- SessionStatus.NetworkError
- SessionStatus.LoadingFromStorage