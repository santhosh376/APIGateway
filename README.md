# API Gateway

Spring Cloud **Gateway** application that fronts downstream microservices. It registers with **Netflix Eureka** so it can resolve service instances by logical name and load-balance traffic using Spring Cloud **LoadBalancer** (`lb://` URIs).

## Stack

- Java 21
- Spring Boot 3.3.3
- Spring Cloud 2023.0.3
- `spring-cloud-starter-gateway`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-cloud-starter-loadbalancer`

## 1. Registering the API Gateway in Eureka
Eureka Service Discovery microservice repo link:
[Service Discovery](https://github.com/santhosh376/servicediscovery)

The gateway is a **Eureka client** via `spring-cloud-starter-netflix-eureka-client` in `pom.xml`. On startup it registers under the application name from configuration:

- **`spring.application.name=APIGateway`** (`src/main/resources/application.properties`)

No `@EnableEurekaClient` annotation is required: with the Eureka client on the classpath, Spring Boot auto-configuration registers this service with the Eureka server.

**Typical setup**

1. Start your **Eureka Server** first (often on `http://localhost:8761` if you use defaults).
2. Start **APIGateway**. It will appear in the Eureka dashboard as **APIGateway**.
3. If Eureka is not at the default URL, set for example:

   ```properties
   eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
   ```

(Adjust host, port, and path to match your Eureka deployment.)

## 2. Testing the gateway with Product Service and User Service

Routing is defined in `application.properties`. The gateway is meant to be exercised by calling **HTTP endpoints on the gateway**; those requests are proxied to the microservices that Eureka knows about.

**Product Service (active route)**
productservice microservice repo link:
[Product Service](https://github.com/santhosh376/productservice)

- **Predicate:** paths under `/products/*`
- **Target:** `lb://productservice` (client-side load balancing to instances registered in Eureka as **`productservice`**)

Example (gateway default port is **8080** unless you set `server.port`):

```http
GET http://localhost:8080/products/...
```

Replace the path suffix with whatever your Product Service exposes.

**User Service**
userService microservice repo link: 
[User Service Authorization](https://github.com/santhosh376/userServiceAuthorization)

There is a commented example route mapping `/users/*` to a backend. To test the User Service through the gateway the same way as Product Service, enable a route whose **`uri`** is the Eureka service ID of your User Service (for example `lb://userservice`), matching how that app registers with Eureka. Until that route is enabled and aligned with your User Service’s Eureka name, only the Product Service path above is active in the current configuration.

## Note: downstream services must register in Eureka first

**Product Service** and **User Service** must **already be registered as Eureka clients** with the same Eureka server the gateway uses. The gateway does not hard-code instance hosts for `lb://` routes; it asks Eureka for healthy instances of `productservice` (and, when configured, your user service id). If a service is not registered, or its Eureka `spring.application.name` does not match the `lb://` name in the gateway route, the gateway cannot route to it successfully.

**Suggested order to run things**

1. Eureka Server
2. Product Service and User Service (each registers itself)
3. API Gateway

## Build and run

```bash
./mvnw spring-boot:run
```

Or build a JAR and run:

```bash
./mvnw -q -DskipTests package
java -jar target/APIGateway-0.0.1-SNAPSHOT.jar
```

## Configuration reference

| Setting | Role |
|--------|------|
| `spring.application.name` | Eureka registration name for this gateway |
| `spring.cloud.gateway.routes[*]` | Path predicates and `lb://` service IDs for downstream apps |

See `src/main/resources/application.properties` for the exact route definitions.
