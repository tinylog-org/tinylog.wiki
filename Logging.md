Unlike other logging frameworks, tinylog has a static logger. Thus, the logger class can be used directly without creating an instance of the logger.

tinylog supports five different severity levels: trace, debug, info, warning, and error. The logging methods are named according to the severity levels (e.g. `Logger.trace()` for trace). An exception is the severity level warning with the associated logging method `Logger.warn()`. Which severity levels are to be output and which are not is [configurable](Configuration#severity-level).

## Plain Text

The probably most common logging method is the plain text output:

```java
Logger.trace("Hello World!");
Logger.debug("Hello World!");
Logger.info("Hello World!");
Logger.warn("Hello World!");
Logger.error("Hello World!");
```

## Text with Arguments

Texts can be assembled at runtime by using "{}" placeholders. Due to performance reasons, "{}" placeholders should be used instead of manual concatenation of strings by using the "+" operator.

```java
Logger.trace("Divide {} by {}", a, b);
Logger.debug("Divide {} by {}", a, b);
Logger.info("Divide {} by {}", a, b);
Logger.warn("Divide {} by {}", a, b);
Logger.error("Divide {} by {}", a, b);
```

Numbers can be formatted by using a [DecimalFormat-compatible pattern](https://docs.oracle.com/javase/9/docs/api/java/text/DecimalFormat.html) within the curly brackets of the pattern.

```java
Logger.trace("Income: {0.00} EUR", amount);
Logger.debug("Income: {0.00} EUR", amount);
Logger.info("Income: {0.00} EUR", amount);
Logger.warn("Income: {0.00} EUR", amount);
Logger.error("Income: {0.00} EUR", amount);
```

Conditional formatting of numbers is possible by using a [ChoiceFormat-compatible pattern](https://docs.oracle.com/javase/9/docs/api/java/text/ChoiceFormat.html) within the curly brackets of the pattern.

```java
Logger.trace("There {0#are no files|1#is one file|1<are {} files}", count);
Logger.debug("There {0#are no files|1#is one file|1<are {} files}", count);
Logger.info("There {0#are no files|1#is one file|1<are {} files}", count);
Logger.warn("There {0#are no files|1#is one file|1<are {} files}", count);
Logger.error("There {0#are no files|1#is one file|1<are {} files}", count);
```

## Objects

For performance reasons, objects should never be logged by calling the `toString()` method. tinylog has its own method to log objects, which only calls the `toString()` method if a log entry is actually output.

```java
Logger.trace(LocalDate.now());
Logger.debug(LocalDate.now());
Logger.info(LocalDate.now());
Logger.warn(LocalDate.now());
Logger.error(LocalDate.now());
```

## Exceptions

Exceptions and other throwables can be directly passed to a logging method. An additional textual message is optional.

```java
Logger.trace(ex);
Logger.debug(ex);
Logger.info(ex);
Logger.warn(ex);
Logger.error(ex);
```

In tinylog, exceptions are always the first argument and are passed before a message or other arguments.

```java
Logger.trace(ex, "Cannot divide {} by {}", a, b);
Logger.debug(ex, "Cannot divide {} by {}", a, b);
Logger.info(ex, "Cannot divide {} by {}", a, b);
Logger.warn(ex, "Cannot divide {} by {}", a, b);
Logger.error(ex, "Cannot divide {} by {}", a, b);
```

## Lazy Logging

Sometimes a message or an argument has to be computed specifically for logging. For expensive computations, lazy logging with lambda expressions is recommended as they will be only evaluated if a log entry is actually output.

```java
Logger.trace(() -> compute());
Logger.debug(() -> compute());
Logger.info(() -> compute());
Logger.warn(() -> compute());
Logger.error(() -> compute());
```

Lambda expressions can be also passed as arguments for a text with "{}" placeholders:

```java
Logger.trace("Expensive computation: {}", () -> compute());
Logger.debug("Expensive computation: {}", () -> compute());
Logger.info("Expensive computation: {}", () -> compute());
Logger.warn("Expensive computation: {}", () -> compute());
Logger.error("Expensive computation: {}", () -> compute());
```

## Tags

tinylog supports tags for categorizing log entries. Tags can be output as part of the [format pattern](Configuration#format-pattern) or used to forward log entries to [different writers]([format pattern](Configuration#tags)) for example.

```java
Logger.tag("SYSTEM").trace("Hello World!");
Logger.tag("SYSTEM").debug("Hello World!");
Logger.tag("SYSTEM").info("Hello World!");
Logger.tag("SYSTEM").warn("Hello World!");
Logger.tag("SYSTEM").error("Hello World!");
```

If a tag is used extensively, an instance of a tagged logger can be held:

```java
TaggedLogger logger = Logger.tag("SYSTEM");
```

Usually, the static logger is used for untagged log entries. However, it is also possible to get an untagged logger that works exactly like the static logger:

```java
TaggedLogger logger = Logger.tag(null);
```

## Context Values

tinylog has a thread-based context for enriching log entries with additional values. Stored values are only visible for the thread, in which this value has been set, and its child threads. These values can be output as part of the [format pattern](Configuration#format-pattern) for example.

 ```java
ThreadContext.put("user", name);
```

Stored values are present as long as they are not explicitly removed. Therefore, the thread context should be cleared before a thread is returned to a thread pool. This is not necessary for threads that are not reused.

 ```java
ThreadContext.clear();
```