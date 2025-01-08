Input-Output(IO) features avaiable since 1.2.0
> Link: com.mr_toad.lib.mtjava.io

### MTIO - Utilities collection

```java
 public static final ExecutorService IO = Executors.newCachedThreadPool(new ThreadFactoryBuilder()...);
```
Common executor service for IO operations(Like `Util.ioPool()`)

Line reading utilities:
```java
public static ImmutableList<String> readLines(File file) throws IOException {
     return readLines(file.toPath());
}

public static ImmutableList<String> readLines(Path path) throws IOException {
     try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
          return readLines(reader);
     }
}

public static ImmutableList<String> readLines(InputStream stream) throws IOException {
    try (BufferedReader reader = new BufferedReader(new InputStreamReader(stream))) {
         return readLines(reader);
    }
}

public static ImmutableList<String> readLines(BufferedReader reader) {
    return ImmutableList.copyOf(reader.lines().iterator());
}
```

Shutting down IO pools:
```java
public static void shutdownIO() {
     Concurrents.shutdownService(Util.ioPool());
     Concurrents.shutdownService(IO);
}
```

### PathOutputStream - Replace `File` with `Path`

```java
public class PathOutputStream extends FileOutputStream {

    public PathOutputStream(Path file) throws FileNotFoundException {
        super(file.toFile()); //Replace File
    }

    public PathOutputStream(Path file, boolean append) throws FileNotFoundException {
        super(file.toFile(), append);
    }
}
```

