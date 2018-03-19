1. Download the latest version of tinylog 2.x from [GitHub ](https://github.com/pmwmedia/tinylog/releases) and add tinylog-api.jar as well as tinylog-impl.jar to your classpath. If you use a build tool such as Maven or Gradle, you can add both JAR files as [dependencies](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.tinylog%22) instead.

2. Add a logging statement to your applictaion:

	```java
	import org.tinylog.Logger;

	public class Application {

	    public static void main(String[] args) {
	        Logger.info("Hello World!");
	    }

	}
	```

	As you can see, tinylog has a static logger. Therefore, it is not necessary to create an instance of a logger.

3. When you run this small application, you will see the following output in the console:

	```
	2018-03-31 18:15:32 [main] Application.main()
	INFO: Hello World!
	```

4. You can configure tinylog by creating a properties file with the name `tinylog.properties` in the default classpath. If you use a build tool such as Maven or Gradle, it is usually located at `src/main/resources`. For plain IDE projects, it is usually located directly at `src` along with source files and packages.

	Example `tinylog.properties`:

	```properties
	writer        = console
	writer.format = {date: HH:mm:ss.SSS} {level}: {message}
	```

5. When you now run the application, you will see the following output in the console:

	```
	18:29:57.382 INFO: Hello World!
	```

	For a detailed documentation of all configuration parameters, see the [configuration chapter](Configuration.md) and for all logging methods, see the [logging chapter](Logging.md).