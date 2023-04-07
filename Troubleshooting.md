<details><summary><h4>supabase-kt is trying to connect to "localhost"</h4></summary>

If you are on android, make sure you add the following intent:
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Also check if you are using the correct url. If you are using the supabase hosted version, use `https://<project-id>.supabase.co` as the url. If you are using your own supabase instance, use the url of your instance.

</details>

<details><summary><h4>My postgrest select request / bucket list request returns an empty list</h4></summary>

Make sure you are using the correct table name. Also, if you have RLS enabled, make sure your user has access to the table.

</details>

<details><summary><h4>I get an error when I try to use the realtime plugin: IllegalArgumentException: Engine doesn't support WebSocketCapability</h4></summary>

Not all Ktor Engines support Websockets. If you are using Android, you can use OkHttp or CIO instead.

![engines](https://user-images.githubusercontent.com/26686035/228956561-195ea7ef-a442-4e74-93c7-6aac46c0ef1c.png)

</details>

<details><summary><h4>GoTrue#sessionStatus doesn't change when signing up</h4></summary>

If you don't have autoconfirm enabled, your user has to confirm their email/phone number before they can log in. Once they confirm, the session status will change.
On android and ios, you can use deeplinking to automatically login when the user clicks on the confirmation link.

</details>

<details><summary><h4>Serializer for Class 'YourClass' not found</h4></summary>

If you are trying to use a custom class as a parameter in a postgrest request, you have to register a serializer for that class. You can do this by adding the following line to your code:

```kotlin
@Serializable
data class YourClass(
    val id: String,
    val name: String
)
```

</details>
