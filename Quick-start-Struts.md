You can use the `aws-serverless-java-container` library to run a Apache Struts2 based application in AWS Lambda. You can use the library within your Lambda handler to load your Struts application and proxy events to it.

# Manual setup / Converting existing projects

## 1. Import dependencies
The first step is to import the Struts2 implementation of the library:

```xml
<dependency>
    <groupId>com.amazonaws.serverless</groupId>
    <artifactId>aws-serverless-java-container-struts2</artifactId>
    <version>1.2</version>
</dependency>
```

This will automatically also import the `aws-serverless-java-container-core` and `aws-lambda-java-core` libraries.

## Publish your Lambda function

You can follow the instructions in [AWS Lambda's documentation](http://docs.aws.amazon.com/lambda/latest/dg/lambda-java-how-to-create-deployment-package.html) on how to package your function for deployment.

Using Struts2 plugins can end into problems when you bundle your projects withe Shade plugin to an Uber JAR because of conflicting struts-plugin.xml file in each plugin jar file.
The recommended way for Apache Struts would be creating an .zip deployment file with the maven-assembly-plugin.

```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>3.1.0</version>
                <configuration>
                    <descriptors>
                        <descriptor>src/main/assembly/dist.xml</descriptor>
                    </descriptors>
                </configuration>
                <executions>
                    <execution>
                        <id>lambda</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```


# Spring profiles
There are two ways to activate Spring Profiles (as defined with the `@Profile` annotation). We recommend using the static initializer that receives a list of profiles. The Serverless Java Container framework takes care of setting the profile and initializing the application at once.

```java
public class StreamLambdaHandler implements RequestStreamHandler {
    private static SpringLambdaContainerHandler<AwsProxyRequest, AwsProxyResponse> handler;
    static {
        try {
            AnnotationConfigWebApplicationContext applicationContext = new AnnotationConfigWebApplicationContext();
            applicationContext.register(PetStoreSpringAppConfig.class);
            handler = SpringLambdaContainerHandler.getAwsProxyHandler(applicationContext, "profile-1", "profile-2");
        } catch (ContainerInitializationException e) {
            // if we fail here. We re-throw the exception to force another cold start
            e.printStackTrace();
            throw new RuntimeException("Could not initialize Spring framework", e);
        }
    }
    ...
}
```

If you need to reload profiles at runtime, you can use the `SpringLambdaContainerHandler.activateSpringProfiles(String...)` method - **be aware that this operation causes the entire application context to reload, making the following request slower.**  See [`@Profile` documentation](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/context/annotation/Profile.html) for details.

# Optimizing cold start times
Spring relies heavily on introspection to discover resources, beans, and wire your application together. Introspection can be CPU-intensive and contributes to the cold start time of a Java application. There are a number of optimization we can make in our Spring application to minimize cold start times in Lambda.

## Static handlers
In our examples above, the `SpringLambdaContainerHandler` is declared as a static variable in the `RequestStreamHandler` implementation and initialized in a static block. This means Lambda executes the code as it starts the JVM, giving you better performance out of the gate.

```java
private static SpringLambdaContainerHandler<AwsProxyRequest, AwsProxyResponse> handler;
static {
    try {
        handler = SpringLambdaContainerHandler.getAwsProxyHandler(PetStoreSpringAppConfig.class);
    } catch (ContainerInitializationException e) {
        // if we fail here. We re-throw the exception to force another cold start
        e.printStackTrace();
        throw new RuntimeException("Could not initialize Spring framework", e);
    }
}
```

## Avoid component scan
The Spring `@ComponentScan` annotation can receive a package and automatically scans all of the classes in the package for Spring-related configuration, resources, and beans. While this comes very handy during development, when classes are changing frequently, it forces the Spring framework to perform the notoriously heavy operation of discovering all of the necessary classes at is starts. Before deploying your application to AWS Lambda, you should consider switching from the `@ComponentScan` annotation to direct `@Import` of your classes.

```java
@Configuration
@Import({ PetsController.class })
public class PetStoreSpringAppConfig {
    ...
}
```

Starting the `SpringLambdaContainerHandler` with the `PetStoreAppConfig` class above, allows Spring to introspect only the classes you declared in your `@Import` statement - which are also already loaded by the JVM - thus avoiding the heavy task of scanning an entire package.

## Avoid relationship autowiring
The Spring container can automatically wire relationships between collaboration beans using introspection of the bean classes. This eliminates the need to explicitly specify the relationships as properties or constructor arguments within the application configuration metadata.

Instead, use the `@Autowired` annotation to load the bean from a class you previously declared in your `@Import` annotation.

## Avoiding Constructor Injection by Name
To associate parameter names with their respective bean, Spring requires the to be compiled with the debug flag enabled. Spring caches the relationship on disk, which causes significant I/O time penalty. Use the `@ConstructorProperties` annotation instead.

```java
public class Pet {
  @ConstructorProperties({"name", "breed"})
  public Pet(String name, String breed) {
    this.name = name;
    this.breed = synopsis;
  }
}
````
