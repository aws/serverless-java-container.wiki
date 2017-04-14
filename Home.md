AWS Serverless Java Container makes it easy to run your Spring, Jersey, or Spark applications using AWS Lambda and Amazon API Gateway. The library defines a set of interfaces and abstract classes required to support other frameworks in the future.

# Quick starts
* **[[Spring|Quick-start---Spring]]** - `aws-serverless-java-container-spring`
* **Jersey** - `aws-serverless-java-container-jersey`
* **Spark** - `aws-serverless-java-container-spark`

# How it works
The primary purpose of the library is to act as a container; it receives events object from Lambda and translates them to a request object for the framework. Similarly, it translates responses from the framework into valid return values for API Gateway.

## Event translation
To translate incoming events, the library declares two abstract classes: The [`RequestReader`](https://github.com/awslabs/aws-serverless-java-container/blob/master/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/internal/RequestReader.java) and the [`ResponseWriter`](https://github.com/awslabs/aws-serverless-java-container/blob/master/aws-serverless-java-container-core/src/main/java/com/amazonaws/serverless/proxy/internal/ResponseWriter.java). Both these classes use generic types for the input and output objects. Implementing libraries, such as the [Jersey one](https://github.com/awslabs/aws-serverless-java-container/tree/master/aws-serverless-java-container-jersey), extend these classes to support their types.

Out of the box, the library supports [proxy integration events](http://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-set-up-simple-proxy.html#api-gateway-set-up-lambda-proxy-integration-on-proxy-resource). 