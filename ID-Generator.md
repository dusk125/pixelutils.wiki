# ID Generator
The motivation behind this tool was that I needed a thread-safe way to essentially increment an integer for use as a key in a map.

```
idgen := pixelutils.NewIDGen()

id := idgen.Gen()
```

`Gen()` can be called from multiple different threads.