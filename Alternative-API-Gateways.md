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