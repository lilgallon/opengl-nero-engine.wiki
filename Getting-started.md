# Import the engine
## Using .jar
Download the .jar from the github [release page](https://github.com/N3ROO/nero-engine/releases). Then import it to your project as an external library.

## Using maven
Add these lines to maven:

```xml
<dependency>
    <groupId>io.github.n3roo</groupId>
    <artifactId>nero-engine</artifactId>
    <version>**Engine still not released**</version>
</dependency>
```

# Start the engine
To start the engine you only need one line of code. Then you can use everything you want with the engine.

```java
public static void main(String[] args){
    NeroEngine.start();
    // Your code
}
```

# Logger
If you want to log, you should use the [log4j2](https://logging.apache.org/log4j/2.x/) logger since the engine already uses this one, and it is already configurated. To use it you need to add these lines to maven:

```xml
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.11.1</version>
</dependency>
<dependency>
     <groupId>org.apache.logging.log4j</groupId>
     <artifactId>log4j-core</artifactId>
      <version>2.11.1</version>
</dependency>
```

Then, you need to use:
```java
private static final Logger LOGGER = LogManager.getLogger(NeroEngine.class.getName());

private void foo(){
    LOGGER.info("some info");
    LOGGER.warn("some warning");
    // and so on
}