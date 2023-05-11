# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Managing files within a bucket can be done by using either the from method the get method:

```kotlin
client.storage["bucketId"].delete("fileId")
```

### More examples:

**Uploading files**

```kotlin
val bucket = client.storage["images"]

bucket.upload("landscape.png", bytes)

//upload a file (jvm)
bucket.upload("landscape.png", File("landscape.png"))
```

**Downloading files**

```kotlin
val bytes = bucket.downloadPublic("landscape.png") //download public for public buckets and download authenticated for private buckets

bucket.downloadTo("landscape.png", File("landscape.png"))

//transform the image when downloading
val bytes = bucket.downloadPublic("landscape.png") {
    quality = 80
    size(700, 400)
    fill()
}
```

### Uploading/downloading with download progress listener

Each upload and download method has a flow variant that allows you to listen to the download progress.

**Uploading as a flow**
```kotlin
client.storage["icons"].uploadAsFlow("test.png", File("test.png").readBytes()).collect {
    when(it) {
        is UploadStatus.Progress -> println("Percent done: ${it.sent.toDouble() / it.total.toDouble() * 100}")
        is UploadStatus.Success -> println("Done: ${it.key}")
    }
}
```

**Downloading as a flow**
```kotlin
client.storage["icons"].downloadPublicAsFlow("1654898740006.jpg").collect { status ->
    when(status) {
        is DownloadStatus.Progress -> println("Percent done: ${status.received.toDouble() / status.total.toDouble() * 100}")
        is DownloadStatus.Success -> println("Done: ${status.data.size} bytes")
    }
}
```

-> This works for all different uploading/downloading methods including update. 