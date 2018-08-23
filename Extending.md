tinylog is extendable and it is possible to develop custom writers as well as custom policies. How this works, what has to be considered, and what possibilities are there, is explained by means of examples.

## Custom Writer

A custom writer simply implements the interface [Writer](https://github.com/pmwmedia/tinylog/blob/v2.0/tinylog-impl/src/main/java/org/tinylog/writers/Writer.java) with its four methods. Potential properties from the configuration are passed as `Map<String, String>`. Therefor, each writer has to provide a public constructor that accepts a string map. The example below shows a simple writer that just outputs all log entries via `System.out`.

```java
package org.tinylog.example;

import java.util.Collection;
import java.util.EnumSet;
import java.util.Map;

import org.tinylog.core.LogEntry;
import org.tinylog.core.LogEntryValue;
import org.tinylog.writers.Writer;

public class SystemOutWriter implements Writer {

    private final String delimiter;

    public SystemOutWriter(final Map<String, String> properties) {
        delimiter = properties.getOrDefault("delimiter", "-");
    }

    @Override
    public Collection<LogEntryValue> getRequiredLogEntryValues() {
        return EnumSet.of(LogEntryValue.LEVEL, LogEntryValue.MESSAGE);
    }

    @Override
    public void write(LogEntry logEntry) {
        System.out.println(logEntry.getLevel() + " " + delimiter + " " + logEntry.getMessage());
    }

    @Override
    public void flush() {
        System.out.flush();
    }

    @Override
    public void close() {
        // System.out doesn't have to be closed
    }

}
```

Writers have to be registered as a service for tinylog to find them at runtime. If doesn't exist yet, create the directory `META-INF/services` and inside a text file with the name `org.tinylog.writers.Writer`. In this text file, all custom writers can be input line by line with their fully-qualified class names.

For the writer above, `META-INF/services/org.tinylog.writers.Writer` would looks like this:

```
org.tinylog.example.SystemOutWriter
```

Now the writer is ready to be used. For using it in a configuration, the name of the writer is derived from the class name. Spaces are inserted between the words and "Writer" disappears at the end. `SystemOutWriter` becomes `system out` for example.

Configuration of the new custom writer in `tinylog.properties`:

```properties
writer           = system out
writer.delimiter = ::
```

Instead of defining only a delimiter for the output of log entries, the output should be usually completely freely configurable as a format pattern. The class [AbstractFormatPatternWriter](https://github.com/pmwmedia/tinylog/blob/v2.0/tinylog-impl/src/main/java/org/tinylog/writers/AbstractFormatPatternWriter.java) provides this functionality out of the box and also computes all required log entry values automatically. This simplifies the implementation of the writer above with support for format patterns.

```java
package org.tinylog.example;

import java.util.Map;

import org.tinylog.core.LogEntry;
import org.tinylog.writers.AbstractFormatPatternWriter;

public class SystemOutWriter extends AbstractFormatPatternWriter {

	public SystemOutWriter(final Map<String, String> properties) {
		super(properties);
	}

	@Override
	public void write(LogEntry logEntry) {
		System.out.println(render(logEntry));
	}

	@Override
	public void flush() {
		System.out.flush();
	}

	@Override
	public void close() {
		// System.out doesn't have to be closed
	}

}
```

```properties
writer           = system out
writer.format    = {level} :: {message}
```

The class [AbstractFormatPatternWriter](https://github.com/pmwmedia/tinylog/blob/v2.0/tinylog-impl/src/main/java/org/tinylog/writers/AbstractFormatPatternWriter.java) provides also utility methods to write log entries to files. A good example is the [FileWriter](https://github.com/pmwmedia/tinylog/blob/v2.0/tinylog-impl/src/main/java/org/tinylog/writers/FileWriter.java) for understanding how to write log entries to files in a simple and safe way by using the tinylog framework. 

## Custom Policy

Under construction ...