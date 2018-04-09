Typically tinylog 2 is configured via a properties file. The properties file should be put directly in the resource directory under the name `tinylog.properties` so that tinylog finds the properties file automatically. In Maven or Gradle projects, the resource directory is usually `src/main/resources`. Additionally a second properties file can be put in `src/test/resources` to have another configuration for tests. Plain IDE projects without any build tools have usually no dedicated resource directory. In this case, `tinylog.properties` can be put directly in the source directory. In plain Eclipse projects, for example, the source directory is usually just `src`.

Example for a simple properties file for writing all log entries with the severity level info and higher to `log.txt`:

```properties
writer       = file
writer.file  = log.txt
writer.level = info
```

If the properties file has another name than `tinylog.properties` or is stored somewhere else in the classpath or on the filesystem, the path can be passed via the system property `tinylog.configuration`.

Example:

```
java -jar -Dtinylog.configuration="/tinylog/configuration.properties" application.jar
```

It is also possible to override properties that are set in `tinylog.properties` or add additional properties via system properties. The property names for system properties are the same as in `tinylog.properties`, but require a prefix "tinylog.".

Example for overriding the severity level:

```
java -jar -Dtinylog.writer.level="debug" application.jar
```

tinylog can also configured programmatically by using the class `Configuration`. Individual properties can be set or override via `Configuration.set(String key, String value)`. A complete configuration can also be passed as a map via `Configuration.replace(Map<String, String> configuration)`. All properties that have already been set are overwritten. The configuration of tinylog is immutable. When the first log entry is issued, further configuration changes are ignored.

## Locale

The locale is primarily used for formatting numbers and dates. If not explicitly set, the default locale of the JVM is used.

Example:

```properties
locale = en_US
```