Managing files within a bucket can be done by using either the from method the get method:

```kotlin
client.storage["bucketId"].delete("fileId")
```

### More examples:

**Uploading files:**

```kotlin
val bucket = client.storage["images"]

bucket.upload("landscape.png", bytes)

//upload a file (jvm)
bucket.upload("landscape.png", File("landscape.png"))
```

**Downloading files:**

```kotlin
val bytes = bucket.download("landscape.png")

bucket.downloadTo("landscape.png", File("landscape.png"))
```