Input-Output(IO) features avaiable since 1.2.0
> Link: com.mr_toad.lib.mtjava.io

### MTIO:

Utilities collection

```
 public static final ExecutorService IO = Executors.newCachedThreadPool(new ThreadFactoryBuilder().setNameFormat("MTIO-Worker-" + WORKERS.getAndIncrement()).setUncaughtExceptionHandler(MTIO::uncaught).build());
```

Common executor service for IO operations(Like `Util.ioPool()`)

Other utils needs for new IO pool...
```
    public static void shutdownUncommon() {
        Util.shutdownExecutors();
        shutdownService(IO); //Shutdown vanilla Background, IO and MTIO pools
    }
    
    //setup uncaught
    public static void uncaught(Thread pool, Throwable tr) {
        Util.pauseInIde(tr);
        if (tr instanceof CompletionException) {
            tr = tr.getCause();
        }

        if (tr instanceof ReportedException) {
            Bootstrap.realStdoutPrintln(((ReportedException)tr).getReport().getFriendlyReport());
            System.exit(-1);
        }

        ToadLib.LOGGER.error("Caught exception in thread '{}'", pool, tr);
    }
 
    //shutdown
    public static void shutdownService(ExecutorService service) {
        service.shutdown();

        boolean flag;
        try {
            flag = service.awaitTermination(3L, TimeUnit.SECONDS);
        } catch (InterruptedException interruptedexception) {
            flag = false;
        }

        if (!flag) {
            service.shutdownNow();
        }
    }

```

### PathOutputStream

Replace `File` with `Path`, nothing special.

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

