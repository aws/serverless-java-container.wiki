AWS Serverless Java Container makes it easy to run your Spring, Spring Boot, Jersey, Struts 2, or Spark applications in AWS Lambda with Amazon API Gateway or an Application Load Balancer. The library defines a set of interfaces and abstract classes required to support other frameworks in the future. Serverless Java Container starts each framework acting as a Servlet container, such as Tomcat, and translates API Gateway proxy events into the request format accepted by the underlying framework, such as an `HttpServletRequest` or `ContainerRequest`. HTTP responses from the frameworks are translated in the object structure API Gateway expects as a return value from Lambda.

# Quick starts
* **[[Spring|Quick-start---Spring]]** - `aws-serverless-java-container-spring`
* **[[Spring Boot 1.x (removed starting with Release 1.6)|Quick-start---Spring-Boot]]** - `aws-serverless-java-container-spring`
* **[[Spring Boot 2 (removed with Release 2.0)|Quick-start---Spring-Boot2]]** - `aws-serverless-java-container-springboot2`
* **[[Spring Boot 3 and WebFlux|Quick-start---Spring-Boot3]]** - `aws-serverless-java-container-springboot3`
* **[[Jersey|Quick-start---Jersey]]** - `aws-serverless-java-container-jersey`
* **[[Spark|Quick-start---Spark]]** - `aws-serverless-java-container-spark`
* **[[Struts2|Quick-start---Struts]]** - `aws-serverless-java-container-struts2`

# How it works
The primary purpose of the library is to act as a Servlet container; it receives events object from Lambda and translates them to a request object for the framework. Similarly, it translates responses from the framework into valid return values for API Gateway.

# Compatibility
The current version of AWS Serverless Java Container (`2.x`) is compatible with Jakarta EE platform 9 and higher (`jakarta.*` namespace). For applications using an older version of the Jakarta EE platform (`javax.*` namespace) it's required to use version `1.x` of Serverless Java Container library.

# Lambda handler classes
The framework can be used with both [POJO](https://docs.aws.amazon.com/lambda/latest/dg/java-handler-io-type-pojo.html) and [stream](https://docs.aws.amazon.com/lambda/latest/dg/java-handler-io-type-stream.html) handlers. For applications that leverage context values from custom authorizers, we recommend using a stream handler: The framework uses Jackson's `@JsonAnySetter`/Getter annotations to extract custom values from the authorizer context, the serializer included in AWS Lambda does not process annotated fields. In all our samples, we use the `RequestStreamHandler` interface and the `proxyStream` method of the Serverless Java Container library. With a POJO-based handler, you can use the `proxy` method of the handler object directly.

This is the basic example of a stream handler using Jersey:

```java
public class StreamLambdaHandler implements RequestStreamHandler {
    private static final ResourceConfig jerseyApplication = new ResourceConfig()
                                                             .packages("com.amazonaws.serverless.sample.jersey")
                                                             .register(JacksonFeature.class);
    private static final JerseyLambdaContainerHandler<AwsProxyRequest, AwsProxyResponse> handler
            = JerseyLambdaContainerHandler.getAwsProxyHandler(jerseyApplication);

    @Override
    public void handleRequest(InputStream inputStream, OutputStream outputStream, Context context)
            throws IOException {
        handler.proxyStream(inputStream, outputStream, context);
    }
}
```

If you are using **Lambda Function URLs** or **HTTP APIs** instead of **Rest APIs** with Amazon API Gateway and plan to use [version 2.0 of the integration event](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html), you can call the `getHttpApiV2ProxyHandler` method to get a pre-configured `ContainerHandler` object:

```java
private static final JerseyLambdaContainerHandler<HttpApiV2ProxyRequest, AwsProxyResponse> handler
            = JerseyLambdaContainerHandler.getHttpApiV2ProxyHandler(jerseyApplication);
```

In the example above, and all other sample applications, the main `LambdaContainerHandler` is declared in a static block as a class member. This is because static variables are initialized with the runtime (the JVM) as AWS Lambda launches our function, which gives us better performance.

The [**samples**](https://github.com/awslabs/aws-serverless-java-container/tree/main/samples) directory in the repository contains a sample pet store application for each framework. All of the samples include a stream handler as well as a [SAM template](https://github.com/awslabs/serverless-application-model) for deployment.

# Deploying the sample applications
The [samples](https://github.com/awslabs/aws-serverless-java-container/tree/main/samples) folder includes a simple pet store application implemented with each framework supported by this library. With each application, we have included a Maven `pom.xml` file, Gradle build file, and a [SAM template](https://github.com/awslabs/serverless-application-model).The easiest way to deploy the samples it to use the [SAM CLI](https://github.com/awslabs/aws-sam-cli).

**Before proceeding**, make sure you have [Gradle](https://gradle.org/) or [Maven](https://maven.apache.org/) installed, the [AWS CLI](https://aws.amazon.com/cli/) installed and configured with a set of AWS credentials, and the [SAM CLI](https://github.com/awslabs/aws-sam-cli).

* Using a shell, navigate to the folder for the sample application

```bash
$ cd ~/library-folder/samples/spark/pet-store
```

* In the root folder of the application, run the build command to compile the code and prepare a deployment package for AWS Lambda

```bash
$ sam build
```

* Once the build completes, use the guided deployment process in the SAM CLI to deploy the application to your AWS account

```bash
$ sam deploy --guided
```

* The deploy command outputs the API endpoint you can use to test the sample app. Use a browser or `curl` in your shell to test the API 

```bash
...
---------------------------------------------------------------------------------------------------------
OutputKey-Description                        OutputValue
---------------------------------------------------------------------------------------------------------
PetStoreApi - URL for application            https://xxxxxxxxxx.execute-api.us-west-2.amazonaws.com/pets
---------------------------------------------------------------------------------------------------------

$ curl https://xxxxxxxxxx.execute-api.us-west-2.amazonaws.com/pets
```

## Asynchronous initialization
Since version 1.4 of the framework, we have added the ability to initialize the frameworks in a background thread to avoid exceeding Lambda's cold start maximum time (10 seconds). To initialize the framework asynchronously, you can use the `HandlerBuilder` object with an `AsyncInitializationWrapper`:

```java
SpringBootLambdaContainerHandler<AwsProxyRequest, AwsProxyResponse> handler =
        new SpringBootProxyHandlerBuilder<AwsProxyRequest>()
                    .defaultProxy()
                    .asyncInit()
                    .springBootApplication(SlowTestApplication.class)
                    .buildAndInitialize();
```

Starting the handler in this way will cause this library to create a background thread and call the initialize method of the framework in the background thread. If the 10 seconds timeout expires and the framework has not completed its initialization, this library returns control to Lambda and continue waiting inside the handler method when it receives the first event. By default, the library will wait for up to **20 seconds** for the initialization to complete - 10 seconds of Lamnda init time + 10 seconds inside the handler method. You can customize this timeout using the `ContainerConfig` object.

```java
// set the initialization timeout to 29 seconds
LambdaContainerHandler.getContainerConfig().setInitializationTimeout(29_000);

SpringBootLambdaContainerHandler<AwsProxyRequest, AwsProxyResponse> handler =
        new SpringBootProxyHandlerBuilder<AwsProxyRequest>()
                    .defaultProxy()
                    .asyncInit()
                    .springBootApplication(SlowTestApplication.class)
                    .buildAndInitialize();
```

## Application Load Balancer integration
To use an AWS Lambda function created with serverless-java-container as a target for an Application Load Balancer (ALB), you must first enable [multi-value headers support](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/lambda-functions.html#multi-value-headers).

## Security and API Gateway context
API Gateway supports authentication and authorization using IAM credentials ([SigV4](https://docs.aws.amazon.com/general/latest/gr/signature-version-4.html)) or bearer tokens via [Cognito User Pools](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) or [custom authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/use-custom-authorizer.html).

The library contains a default implementation of the SecurityContextWriter that supports API Gateway's proxy integration. The generated security context uses the API Gateway `$context` object to establish the request security context.

The [`Principal`](https://docs.oracle.com/javase/8/docs/api/java/security/Principal.html) object is populated for all requests in the `SecurityContext` and can be retrieved from the `ServletRequests` and Jersey's `ContainerRequest` or injected in an object.

With Jersey, you can inject the `SecurityContext` using the `@Context` annotation.
```java
@Path("/test") @GET
public String testPrincipal(@Context SecurityContext securityContext) {
    Principal principal = securityContext.getUserPrincipal();

    // the possible values for the authentication scheme are 
    // 1. CUSTOM_AUTHORIZER
    // 2. COGNITO_USER_POOL
    // 3. AWS_IAM
    // These are defined as constants in the AwsProxySecurityContext object
    String authScheme = securityContext.getAuthenticationScheme();
}
```

For servlet-based implementations such as Spring and Spark, you can retrieve the principal from the `HttpServletRequest` object using the `getUserPrincipal()` method.
```java
@RequestMapping(path = "/test", method=RequestMethod.GET)
public String test(HttpServletRequest request, ServletResponse response) {
    Principal principal = request.getUserPrincipal();
    return "Hello, " + principal.getName() + "!";
}
```

Behind the scenes, for requests authorized via IAM credentials, all information about the user is available in the [`ApiGatewayRequestContext`](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/model/ApiGatewayRequestContext.java) object and its `identity` property. Custom authorizer data, including any custom values, are stored in the [`ApiGatewayAuthorizerContext`](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/model/ApiGatewayAuthorizerContext.java) object.

Context information that are not part of the standard HTTP request, such as the Cognito identity or custom authorizer claims, are stored in request attributes by the [`RequestReader` object](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/internal/servlet/AwsProxyHttpServletRequestReader.java#L38). From your implementations, you can access this data using the `getAttribute(String)` method of the request object. The example below extracts the API Gateway context property from the request and reads the "picture" value from the custom authorizer claims.

```java
get("/pets", (req, res) -> {
    ApiGatewayRequestContext ctx = (ApiGatewayRequestContext)req.raw().getAttribute(API_GATEWAY_CONTEXT_PROPERTY);
    ApiGatewayAuthorizerContext authCtx = ctx.getAuthorizer();
    String picture = authCtx.getContextValue("picture");
});
```

## Servlet filters
You can register [`Filter`](https://jakarta.ee/specifications/servlet/4.0/apidocs/javax/servlet/filter) implementations by implementing a `StartupsHandler` as defined in the `AwsLambdaServletContainerHandler` class. The `onStartup` methods receives a reference to the current `ServletContext`.

```java
handler.onStartup(c -> {
    FilterRegistration.Dynamic registration = c.addFilter("CustomHeaderFilter", CustomHeaderFilter.class);
    // update the registration to map to a path
    registration.addMappingForUrlPatterns(EnumSet.of(DispatcherType.REQUEST), true, "/*");
    // servlet name mappings are disabled and will throw an exception
});
```

## Custom domain names
When using this framework with a custom domain name, you need to explicitly enable the domain name in the `ContainerConfig` object.

```java
LambdaContainerHandler.getContainerConfig().addCustomDomain("api.myserver.com");
```

Unless the custom domain name is explicitly enabled, the `getServerName()` method of the `HttpServletRequest` object will return the default API Gateway domain.

## Request logging
The Serverless Java Container library can log requests to the function's CloudWatch log stream. To format the log for each request, the library relies on implementations of the [`LogFormatter` interface](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/LogFormatter.java). By default, we include an implementation of the interface that generates [Apache combined logs](https://httpd.apache.org/docs/2.4/logs.html). The object is instantiated automatically by the servlet implementation of the library. You can override the formatter to create your own custom log lines using the `setLogFormatter( )` method of the `ContainerHandler` class of your choice.

## Container configuration
The library includes a `ContainerConfig` object. When the handler object is initialized, the config is set to its default values. You can change the configuration by retrieving the singleton config from the `LambdaContainerHandler` object.

```java
LambdaContainerHandler.getContainerConfig().setUseStageAsServletContext(true);
```

The configuration variables are:
* **`serviceBasePath`** - The value of this propety tells the library whether the application is running under a base path. For example, you could have configured your API Gateway to have a `/orders/{proxy+}` and a `/catalog/{proxy+}` resource. Each resource is handled by a separate Lambda functions. For this reason, the application inside Lambda may not be aware of the fact that the `/orders` path exists. Use the `serviceBasePath` property in conjuction with the `stripBasePath` property to remove the `/orders` prefix when routing requests inside the application. Defaults to **`null`**.
* **`stripBasePath`** - Tells the library to remove the base path specified in the `serviceBasePath` property before sending the HTTP request for routing to the underlying framework. Defaults to **`false`**.
* **`uriEncoding`** - Specifies the charset to use when encoding uri components. Defaults to **`UTF-8`**.
* **`consolidateCookieHeaders`** - API Gateway only supports a single header value per key. Some applications could return multiple `Set-Cookie` header in a response. This property tells the framework to group all of the values for the various `Set-Cookie` headers into a single `Set-Cookie` header separating them with `,`. Defaults to **`true`**.
* **`useStageAsServletContext`** - Tells the framework to include the API Gateway stage path in the `HttpServletRequest` context path property. Defaults to **`false`**.
* **`addValidPath`** - Adds a supported base path to the container. This can be used for API Gateway custom domain base path mappings.
* **`addCustomDomainName`** - Adds a supported custom domain name. Domain names need to be explicitly enabled for the `getServerName()` method to return the correct address.
* **`enableLocalhost`** - Enables localhost as a valid domain name for the API. This option enables local testing with the [`SAM CLI`](https://github.com/awslabs/aws-sam-cli) for APIs that use a custom domain name when deployed to AWS.
* **`setQueryStringCaseSensitive`** - Configures case sensitivity when looking up query string parameter names. Defaults to **`false`**. 
* **`addBinaryContentTypes`** - Configures the given content types to be always treated as binary by the framework. 
* **`setDefaultContentCharset`** - Overrides the default charset for requests that do not specify one in the `Content-Type` header. Defaults to **ISO-8859-1**.
* **`setInitializationTimeout`** - Sets the max time aviable to an application to initialize when using an Asynchronous initialization wrapper in milliseconds. Defaults to **20_000**.
* **`setDisableExceptionMapper`** - Disables exception mapping and allows exceptions thrown by the application to bubble up to the Lambda handler object. Defaults to **false**.

## Event translation
To translate incoming events, the library declares two abstract classes: The [`RequestReader`](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/RequestReader.java) and the [`ResponseWriter`](https://github.com/awslabs/aws-serverless-java-container/blob/main/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/ResponseWriter.java). Both these classes use generic types for the input and output objects. Implementing libraries, such as the [Jersey one](https://github.com/awslabs/aws-serverless-java-container/tree/main/aws-serverless-java-container-jersey), extend these classes to support their types.

Out of the box, the library supports [proxy integration events](http://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-set-up-simple-proxy.html#api-gateway-set-up-lambda-proxy-integration-on-proxy-resource). 

## Invoke your application with Kong

Kong is an open-source API gateway and microservices management layer. The Kong server performs a reverse proxy to deliver client requests to upstream services. It handles tasks such as request routing, authentication, rate limiting and logging, and can be used as an alternative to Amazon API Gateway. For more information about Kong, visit it’s [Marketplace profile](https://aws.amazon.com/marketplace/seller-profile?id=f9aca831-797a-4bfa-a024-3d3923c951e6).

### Installation

1. Decide for one of the [different deployment topologies](https://docs.konghq.com/gateway/latest/production/deployment-topologies/) that Kong offers. For this guide, we are using Konnect. Konnect is a quick and easy way to get started as it offers a managed control plane hosted by Kong on AWS.
2. Install the Konnect data plane on AWS Elastic Kubernetes Service (EKS). There are two ways to do this:
    1. Install using the [Ingress Controller](https://github.com/aws-samples/terraform-eks-blueprints-kong-samples/tree/main/examples/konnect-kic). The Kong Ingress Controller (KIC) allows you to declaratively define your Kong resources via templates, enabling you to utilize Infrastructure as Code for your application. You will also have access to the Kong GUI.
    2. Install [without the Ingress Controller](https://github.com/aws-samples/terraform-eks-blueprints-kong-samples/tree/main/examples/konnect-dataplane-graviton). In this method, you will only be able to configure your Kong resources through the Kong GUI.
3. Deploy your AWS Serverless Java Container application. Kong is only compatible with the 1.0 [payload format version](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html), not 2.0. This means you must use the `SpringBootLambdaContainerHandler.getAwsProxyHandler(Application.class)` handler instead of `getHttpApiV2ProxyHandler` for your Serverless Java Container setup.
4. Install the AWS Lambda plugin.
    1. If you installed Kong on EKS using the Ingress Controller, install the plugin with this [documentation](https://docs.konghq.com/hub/kong-inc/aws-lambda/how-to/basic-example/) using the `Declarative (YAML)` tab.
    2. If you installed Kong on EKS without the Ingress Controller, install the plugin using [this tutorial](https://catalog.workshops.aws/kong-konnect/en-US/15-use-cases/158-lambda).

### Test With a Curl Request
```python
$ curl http://<kong-proxy-ip>:<exposed-port>/your/lambda/endpoint -d '{"key": "value"}'
```