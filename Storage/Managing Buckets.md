# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

#### Creating a bucket

```kotlin
client.storage.createBucket(name = "images", id = "images") {
    public = true
    fileSizeLimit = 20.megabytes
    allowedMimeTypes(ContentType.Image.JPG, ContentType.Image.PNG)
}
```

#### Retrieve bucket

```kotlin
val bucket = client.getBucket(id = "id")
```

#### Empty bucket

```kotlin
client.storage.emptyBucket(id = "images")
```

#### Delete bucket

```kotlin
client.storage.deleteBucket(id = "images")
```