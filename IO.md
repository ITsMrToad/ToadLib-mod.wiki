Input-Output(IO) features avaiable since 1.2.0
> Link: com.mr_toad.lib.mtjava.io

### MTIO - Utilities collection

```
 public static final ExecutorService IO = Executors.newCachedThreadPool(new ThreadFactoryBuilder().setNameFormat("MTIO-Worker-" + WORKERS.getAndIncrement()).setUncaughtExceptionHandler(Concurrents::uncaught).build());
```
Common executor service for IO operations(Like `Util.ioPool()`)


### PathOutputStream - Replace `File` with `Path`

```
public class PathOutputStream extends FileOutputStream {

    public PathOutputStream(Path file) throws FileNotFoundException {
        super(file.toFile()); //Replace File
    }

    public PathOutputStream(Path file, boolean append) throws FileNotFoundException {
        super(file.toFile(), append);
    }
}
```

