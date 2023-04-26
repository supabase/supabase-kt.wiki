### Frequent problems

<details><summary>supabase-kt is trying to connect to "localhost"</summary>

If you are on android, make sure you add the following intent:
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Also check if you are using the correct url. If you are using the supabase hosted version, use `https://<project-id>.supabase.co` as the url. If you are using your own supabase instance, use the url of your instance.

</details>

<details><summary>My postgrest select request / bucket list request returns an empty list</summary>

Make sure you are using the correct table name. Also, if you have RLS enabled, make sure your user has access to the table.

</details>

<details><summary>I get an error when I try to use the realtime plugin: IllegalArgumentException: Engine doesn't support WebSocketCapability</summary>

Not all ktor client [engines](https://ktor.io/docs/http-client-engines.html#limitations) support Websockets. If you are using Android, you can use OkHttp or CIO instead.

[![engines](https://user-images.githubusercontent.com/26686035/228956561-195ea7ef-a442-4e74-93c7-6aac46c0ef1c.png)](https://ktor.io/docs/http-client-engines.html#limitations)

</details>

<details><summary>GoTrue#sessionStatus doesn't change when signing up</summary>

If you don't have autoconfirm enabled, your user has to confirm their email/phone number before they can log in. Once they confirm, the session status will change.
On android and ios, you can use deeplinking to automatically login when the user clicks on the confirmation link.

</details>

<details><summary>Serializer for Class 'YourClass' not found</summary>

If you are trying to use a custom class as a parameter in a postgrest request, you have to register a serializer for that class. You can do this by adding the following line to your code:

```kotlin
@Serializable
data class YourClass(
    val id: String,
    val name: String
)
```

</details>

<details><summary>Deeplinking successfull, but gotrue won't initialize a session</summary>

Make sure you call the `handleDeeplinks` method in your activity/fragment. This method will check if the deeplink is valid and if so, it will initialize a session.
Also make sure you specified the right **schema** and **host** in the gotrue plugin. If you are using the supabase hosted version, use `https` as the schema and `auth` as the host.
If that doesn't help, enable logging and check for errors.

</details>

<details><summary>Request failed with TLS sessions are not supported on Native platform</summary>

Assuming you are on the IOS target, try to use the [darwin](https://ktor.io/docs/http-client-engines.html#darwin) ktor client engine.

</details>

**If your problem does not occur here, feel free to create an [issue](https://github.com/supabase-community/supabase-kt/issues/new/choose) or a [discussion](https://github.com/supabase-community/supabase-kt/discussions/new/choose).**