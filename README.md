# A sandbox application for SMS reference backend

## Build and run

```bash
./gradlew build
./gradlew run
```

> NOTE!
> After the app is run at this stage the output might look something like this:
> ```
> % ./gradlew run
> Reusing configuration cache.
> 
> Task :app:run
> SLF4J(W): No SLF4J providers were found.
> SLF4J(W): Defaulting to no-operation (NOP) logger implementation
> SLF4J(W): See https://www.slf4j.org/codes.html#noProviders for further details.
> │████████████▌··│ 83% EXECUTING [49s]
> :app:run
> ```
> That's ok. 'EXECUTING' hanging on some non-100% means that the Gradle task is not complete, because the app is running
> causing gradle task to block and wait.
> You can quit the app by hitting `Ctrl+C`

## Test the application

Command example while application is running.

```bash
curl http://localhost:8080/health
```