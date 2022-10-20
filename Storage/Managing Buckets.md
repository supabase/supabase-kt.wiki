#### Creating a bucket

```kotlin
client.storage.createBucket(name = "images", id = "images", public = false)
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