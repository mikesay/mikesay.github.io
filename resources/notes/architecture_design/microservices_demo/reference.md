# Microsoft eShop (Best for .NET & Event-Driven Architecture)
Found in the dotnet/eShop repository (the modern successor to the classic eShopOnContainers), this reference app showcases .NET Aspire, Domain-Driven Design (DDD), and CQRS patterns. It uses RabbitMQ for event-bus messaging alongside PostgreSQL and Redis, making it ideal if your team works primarily in the Microsoft/.NET ecosystem.  

[github](https://github.com/dotnet/eShop) 

# Google Online Boutique (Best Overall & Most Maintained)
Found in the GoogleCloudPlatform/microservices-demo repository, this cloud-first web store uses 11 polyglot microservices (Go, Python, Node.js, C#, Java) communicating over gRPC. It includes ready-to-use Kubernetes manifests, Helm charts, Kustomize configs, and built-in load generators, making it ideal for demonstrating service meshes (Istio), observability, and multi-language deployments.  

[github](https://github.com/googlecloudplatform/microservices-demo)  
[online demo](https://cymbal-shops.retail.cymbal.dev/)  

# AWS Containers Retail Store Sample App (Best for AWS / EKS & Multi-Database Demos)
Hosted at aws-containers/retail-store-sample-app, this is the official sample application used in AWS EKS workshops. Built with Java, Go, and Node.js, it runs out-of-the-box on any Kubernetes cluster using local containers (MariaDB, Redis, RabbitMQ) via a single kubectl apply or Helm chart, while also allowing you to swap backends for managed cloud services like DynamoDB or RDS.  

[github](https://github.com/aws-containers/retail-store-sample-app)  

# OpenTelemetry Astronomy Shop (Best for Observability & Chaos Testing)
Maintained by the CNCF OpenTelemetry community in the open-telemetry/opentelemetry-demo repository, this is actually an expanded fork of Google's Online Boutique. It features over 15 microservices across 10+ languages (including Rust, C++, Go, .NET, Python, and Java) and comes pre-configured with Grafana, Jaeger, Prometheus, and flagd—a built-in feature-flag tool that lets you inject live failures (like memory leaks or payment service crashes) during a presentation.  

[github](https://github.com/open-telemetry/opentelemetry-demo)  x`
[online doc](https://opentelemetry.io/docs/demo/)  

# Instana Robot Shop (Best for Complex Databases & Observability)
Available at instana/robot-shop, this 8-to-12 microservice e-commerce application uses HTTP/REST and message queues rather than gRPC. Unlike Online Boutique (which relies mostly on Redis/in-memory data), Robot Shop utilizes multiple stateful datastores—MySQL, MongoDB, and Redis—making it better suited for demos involving StatefulSets, PersistentVolumeClaims, and database monitoring.  

[github](https://github.com/instana/robot-shop)  

# Demo Microservices
E-commerce platform showcasing microservice architecture with Spring Cloud, Event-Driven Design, and Cloud-Native patterns. Features service discovery, API gateway, distributed tracing, message queuing, and OAuth2 security. Includes complete deployment guides for Docker, Kubernetes, and AWS.  

[github](https://github.com/miliariadnane/demo-microservices)  
[online doc](https://miliariadnane.gitbook.io/demo-microservices)  

# Weaveworks Sock Shop (Classic REST Microservices)
Detailed in the Weaveworks GitOps Workshop, Sock Shop is a classic polyglot e-commerce demo where services communicate via REST over HTTP. (Note: Because Weaveworks shut down in 2024, the upstream repository is no longer actively maintained, so it is best used only if you specifically need legacy REST/Spring Boot/Go patterns rather than modern gRPC)  

[github](https://github.com/microservices-demo/microservices-demo)  
