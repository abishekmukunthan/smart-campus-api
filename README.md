# Smart Campus Sensor & Room Management API

**Module:** 5COSC022W Client-Server Architectures  
**Technology:** JAX-RS (Jersey 2.32) · Java 8 · Apache Tomcat · Maven  
**Storage:** In-memory `HashMap` / `ArrayList` — no external database  

---

## Table of Contents

1. [API Design Overview](#1-api-design-overview)
2. [Project Structure](#2-project-structure)
3. [How to Build and Run](#3-how-to-build-and-run)
4. [Sample curl Commands](#4-sample-curl-commands)
5. [Conceptual Report — Question Answers](#5-conceptual-report--question-answers)

---

## 1. API Design Overview

This project implements a RESTful web service for the University's Smart Campus initiative using the JAX-RS framework (Jersey implementation). The API manages two core physical entities — **Rooms** and **Sensors** — and maintains a historical log of **Sensor Readings** as a nested sub-resource.

### Resource Hierarchy

```
/api/v1/
├── /rooms
│   ├── GET    — list all rooms
│   ├── POST   — create a new room
│   └── /{roomId}
│       ├── GET    — retrieve one room
│       └── DELETE — decommission a room (blocked if sensors are assigned)
│
└── /sensors
    ├── GET    — list all sensors (supports ?type= filter)
    ├── POST   — register a new sensor (validates roomId exists)
    └── /{sensorId}
        ├── GET    — retrieve one sensor
        └── /readings
            ├── GET  — retrieve full reading history
            └── POST — append a reading (updates parent sensor currentValue)
```

### Data Models

| Class | Fields |
|---|---|
| `Room` | `id`, `name`, `capacity`, `sensorIds` |
| `Sensor` | `id`, `type`, `status`, `currentValue`, `roomId` |
| `SensorReading` | `id` (UUID), `timestamp` (epoch ms), `value` |

### Pre-seeded Data

| Type | ID | Details |
|---|---|---|
| Room | `LIB-301` | Library Quiet Study, capacity 50 |
| Room | `LAB-101` | Computer Science Lab, capacity 30 |
| Room | `LEC-201` | Main Lecture Hall, capacity 120 |
| Sensor | `TEMP-001` | Temperature, ACTIVE, in LIB-301 |
| Sensor | `CO2-001` | CO2, ACTIVE, in LIB-301 |
| Sensor | `OCC-001` | Occupancy, MAINTENANCE, in LAB-101 |
| Sensor | `TEMP-002` | Temperature, OFFLINE, in LEC-201 |

### Error Handling

All errors return a consistent JSON body:

```json
{
  "errorMessage": "Cannot delete room 'LIB-301'. It still has 2 sensor(s) assigned.",
  "statusCode": 409,
  "documentation": "https://smartcampus.api/docs/errors#room-not-empty"
}
```

| Exception | HTTP Status | Trigger |
|---|---|---|
| `RoomNotEmptyException` | 409 Conflict | DELETE a room that still has sensors |
| `LinkedResourceNotFoundException` | 422 Unprocessable Entity | POST sensor with non-existent roomId |
| `SensorUnavailableException` | 403 Forbidden | POST reading to a MAINTENANCE sensor |
| `GenericExceptionMapper` | 500 Internal Server Error | Any unhandled runtime exception |

---

## 2. Project Structure

```
SmartCampusAPI/
├── pom.xml
└── src/main/java/com/smartcampus/
    ├── SmartCampusApplication.java
    ├── model/
    │   ├── Room.java
    │   ├── Sensor.java
    │   ├── SensorReading.java
    │   ├── ErrorMessage.java
    │   └── DataStore.java
    ├── resource/
    │   ├── DiscoveryResource.java
    │   ├── RoomResource.java
    │   ├── SensorResource.java
    │   └── SensorReadingResource.java
    ├── exception/
    │   ├── RoomNotEmptyException.java
    │   ├── RoomNotEmptyExceptionMapper.java
    │   ├── LinkedResourceNotFoundException.java
    │   ├── LinkedResourceNotFoundExceptionMapper.java
    │   ├── SensorUnavailableException.java
    │   ├── SensorUnavailableExceptionMapper.java
    │   └── GenericExceptionMapper.java
    └── filter/
        └── LoggingFilter.java
```

---

## 3. How to Build and Run

### Prerequisites

- Java 8 or higher
- Apache Maven 3.6+
- Apache Tomcat 9.x

### Step 1 — Clone the repository

```bash
git clone https://github.com/<your-username>/SmartCampusAPI.git
cd SmartCampusAPI
```

### Step 2 — Build the WAR file

```bash
mvn clean package
```

This produces `target/SmartCampusAPI-1.0-SNAPSHOT.war`.

### Step 3 — Deploy to Tomcat

```bash
cp target/SmartCampusAPI-1.0-SNAPSHOT.war /path/to/tomcat/webapps/SmartCampusAPI.war
```

Or in **NetBeans**: right-click the project → *Clean and Build*, then right-click → *Run*.

### Step 4 — Start Tomcat

```bash
# macOS / Linux
/path/to/tomcat/bin/startup.sh

# Windows
/path/to/tomcat/bin/startup.bat
```

### Step 5 — Verify

Open a browser or Postman and navigate to:

```
http://localhost:8080/SmartCampusAPI/api/v1/
```

You should receive a JSON discovery response confirming the API is live.

---

## 4. Sample curl Commands

> Base URL: `http://localhost:8080/SmartCampusAPI/api/v1`

### 1. Discover the API

```bash
curl -X GET http://localhost:8080/SmartCampusAPI/api/v1/ \
  -H "Accept: application/json"
```

### 2. List all rooms

```bash
curl -X GET http://localhost:8080/SmartCampusAPI/api/v1/rooms \
  -H "Accept: application/json"
```

### 3. Create a new room

```bash
curl -X POST http://localhost:8080/SmartCampusAPI/api/v1/rooms \
  -H "Content-Type: application/json" \
  -d '{"id":"ENG-201","name":"Engineering Workshop","capacity":60}'
```

### 4. Register a new sensor

```bash
curl -X POST http://localhost:8080/SmartCampusAPI/api/v1/sensors \
  -H "Content-Type: application/json" \
  -d '{"id":"LIGHT-001","type":"Lighting","status":"ACTIVE","currentValue":300.0,"roomId":"LIB-301"}'
```

### 5. Filter sensors by type

```bash
curl -X GET "http://localhost:8080/SmartCampusAPI/api/v1/sensors?type=Temperature" \
  -H "Accept: application/json"
```

### 6. Add a reading to an active sensor

```bash
curl -X POST http://localhost:8080/SmartCampusAPI/api/v1/sensors/TEMP-001/readings \
  -H "Content-Type: application/json" \
  -d '{"value":25.3}'
```

### 7. Retrieve reading history

```bash
curl -X GET http://localhost:8080/SmartCampusAPI/api/v1/sensors/TEMP-001/readings \
  -H "Accept: application/json"
```

### 8. Get a specific room

```bash
curl -X GET http://localhost:8080/SmartCampusAPI/api/v1/rooms/LIB-301 \
  -H "Accept: application/json"
```

### 9. Attempt to delete a room with sensors — triggers 409

```bash
curl -X DELETE http://localhost:8080/SmartCampusAPI/api/v1/rooms/LIB-301 \
  -H "Accept: application/json"
```

### 10. Attempt to post a reading to a MAINTENANCE sensor — triggers 403

```bash
curl -X POST http://localhost:8080/SmartCampusAPI/api/v1/sensors/OCC-001/readings \
  -H "Content-Type: application/json" \
  -d '{"value":5.0}'
```

---

Part 1: Service Architecture & Setup
Question: Explain the default lifecycle of a JAX-RS Resource class. Is a new instance instantiated for every incoming request, or does the runtime treat it as a singleton? Elaborate on how this architectural decision impacts the way you manage and synchronize your in-memory data structures to prevent data loss or race conditions.
Answer: Speaking about the default JAX-RS provider implementation, it relies on the request scope, which means that each time a new HTTP request is received, the new instances of the declared classes will be created. Right after sending the response, the instance will be disposed and might be collected as garbage. This scope is the default one in JAX-RS specification and is used in the current project.

Therefore, it becomes evident that using this particular scope means applying some specific data persistence mechanism. As was already pointed out, each request will have its own instance of a class, which means that using instance variables for data storage will cause this information to disappear right after the end of the request processing. In other words, any attempt to accumulate or share data via instance variables would fail.

However, this problem can be addressed through data storage in the DataStore class as a set of static fields (via HashMap). Static fields belong to the class instead of being properties of an instance and therefore will remain alive during the entire program lifecycle, meaning that any resource instance may have access to them.
However, this involves a trade-off between thread safety, meaning that if one is working in a multi-threading environment, then there will be multiple simultaneous calls to the HashMap class to modify the HashMap instance. The correct approach here would be replacing HashMap with ConcurrentHashMap.

Question 1.2 HATEOAS and the Benefits of Hypermedia 
Question: Why is the provision of 'Hypermedia' (links and navigation within responses) considered a hallmark of advanced RESTful design (HATEOAS)? How does this approach benefit client developers compared to static documentation?

Answer: The concept of HATEOAS, which stands for Hypermedia as the Engine of Application State, involves providing links between resources and available actions, rather than having the client form URLs by itself. This level is regarded as the most mature of all in terms of REST, as it provides true self-description of an API independent of client assumptions.
In our case, the discovery link GET /api/v1/ returns a map called resources which includes URIs for all collections, giving any client the ability to navigate through the entire API using a single known point.
The primary advantage over static documentation lies in resilience to changes. In the case of static documentation, when the URI hierarchy on the server side changes, such as from /api/v1/rooms to /api/v2/spaces, all clients that have the previous URI hardcoded will fail and need to be fixed manually. Using HATEOAS, the client will request the discovery URI again and traverse the updated links without having to modify any client code. This approach lessens the dependency of the client on the server, increases the resilience of the API to changes, and decreases the work of maintaining documentation for developers.

Part 2: Room Management 
Question 2.1 Returning IDs vs Full Objects in Collection Endpoints Question: When returning a list of rooms, what are the implications of returning only IDs versus returning the full room objects? Consider network bandwidth and client-side processing.

Answer:

As for Hypermedia As The Engine Of Application State (HATEOAS), this idea implies that the URI structure of all related actions and resources must be provided by an API response, rather than being determined by the client itself. In turn, such implementation of hypermedia APIs is considered the most RESTful solution, as it makes an API completely independent and self-descriptive of its clients.

Indeed, using the discovery GET /api/v1/ endpoint, which provides all the needed URIs for resource exploration, we give our clients the opportunity to explore an API starting from a single entry point, regardless of their knowledge about the URI structure of the API.

The main advantage of such approach over the use of static documentation in this case is higher resistance to URI changes. Indeed, if the server-side URI structure changes because, for example, the /api/v1/rooms path is renamed into /api/v2/spaces, then all the clients will stop working properly, as their URI will become invalid. In contrast, if the API uses HATEOAS, all clients will just fetch the updated discovery endpoints and start following the newly formed links to resources.

Question 2.2 Idempotency of the DELETE Operation 
Question: Is the DELETE operation idempotent in your implementation? Provide a detailed justification by describing what happens if a client mistakenly sends the exact same DELETE request for a room multiple times.

Answer:

By definition, the DELETE operation on the resource should be idempotent, which complies with the rules of the HTTP operation. Idempotence means that repeating requests several times will lead to the state of the server similar to performing only one single request. Idempotence does not mean that each call to the API endpoint should be identical in terms of status code returned.
In this case, after the first request, the room will be deleted and receive the response with the status code of 204 No Content. All subsequent DELETE requests will get the status code 404 Not Found because the resource no longer exists. That does not break the principle of idempotence as it refers to returning the information about the state of the server.
However, in the case of the presence of sensors associated with the room, the RoomNotEmptyException error will be thrown until the sensors are removed from the room.

Part 3: Sensor Operations & Linking
Question 3.1 @Consumes Annotation and Content-Type Mismatch 
Question: We explicitly use the @Consumes(MediaType.APPLICATION_JSON) annotation on the POST method. Explain the technical consequences if a client attempts to send data in a different format, such as text/plain or application/xml. How does JAX-RS handle this mismatch?
Answer:

The @Consumes annotation indicates the media types accepted by a resource method and their deserialization. In the course of resource method invocation provided by the application, there will be performed a check of whether there is a match between the Content-Type of the incoming message and the corresponding value set in the annotation @Consumes.
If a client makes a request that has either Content-Type: text/plain or Content-Type: application/xml for the resource method with the @Consumes(MediaType.APPLICATION_JSON), then there is no MessageBodyReader component capable of transforming the received content type into the appropriate type of object in Java. The runtime returns HTTP 415 Unsupported Media Type and, consequently, the invocation of the business logic never occurs. None of the transitions takes place because the application is completely unaware of such request at all.
This behavior is intentional and useful since the @Consumes annotation can be considered a contract.

Question 3.2 @QueryParam vs Path Parameters for Filtering
Question: You implemented this filtering using @QueryParam. Contrast this with an alternative design where the type is part of the URL path (e.g., /sensors/type/CO2). Why is the query parameter approach generally considered superior for filtering and searching collections?
Answer:

The @Consumes annotation specifies the set of Content-Type media types for which the method can accept the request. Prior to making the request, the Content-Type header found in the incoming message will be compared against the set specified by the @Consumes annotation.In REST architectural style, the difference between path parameters and query parameters should be noted. Path parameters point to a unique resource. The path '/sensors/TEMP-001' is interpreted as 'the resource of the sensor identified as TEMP-001'. Path parameters refer to resources, but query parameters describe/make modifications to the representation of the resources collection.
In my opinion, there is something wrong about the usage of /sensors/type/CO2 as path parameters. Firstly, it is not clear whether 'type' is an identifier of the sensors or not. Secondly, there can be naming conflicts making it impossible to define the filter correctly. Specifically, if some sensor has 'type' as its name, then a naming conflict appears. Last but not least, one cannot access /sensors anymore.
With the help of the @Consumes annotation, you can indicate the media type of the corresponding resource method. Thus, JAX-RS will verify that the media type of the client's request corresponds to the media type defined by @Consumes.
There are at least four benefits associated with the usage of @QueryParam annotations instead of other options (/sensors/CO2). Firstly, you have access to the resources at /sensors even though the filter exists. Secondly, chaining several filters is relatively simple. For example, consider the filter /sensors?type=CO2&status=ACTIVE. Thirdly, you are aware that the filter applies to the result of the resource. Finally, it conforms to the HTTP specification.

Part 4: Deep Nesting with Sub-Resources 
Question 4.1 The Sub-Resource Locator Pattern 
Question: Discuss the architectural benefits of the Sub-Resource Locator pattern. How does delegating logic to separate classes help manage complexity in large APIs compared to defining every nested path in one massive controller class?

Answer:

This design pattern in the JAX-RS is known as the Sub-Resource Locator. The method from this class is annotated with the @Path annotation but not annotated with other annotations such as @GET or @POST. This method does not process any requests; its function is only to return a new object from another resource class, which will be further analyzed by the run time according to the matching path and HTTP method.
Here, SensorResource contains a sub-resource locator method that handles the path /{sensorId}/readings, but it just returns an object of the SensorReadingResource class and all read operation methods are performed on this class instead.
There are many advantages to using this architecture. Firstly, it adheres to the principle of single responsibility where SensorResource handles sensor resources and SensorReadingResource handles the reading history – both of which are completely independent classes without the responsibilities of each other. Secondly, this architecture ensures that the classes will be smaller in size and easier to manage because they do not have overlapping functionalities. Finally, it makes sure that any future additions such as adding the endpoints "/sensors/{id}/alerts" or "/sensors/{id}/configuration" would just require a new class and a new function for the locator.

Question 4.2 Historical Data Management and Side Effects

When a new reading is added:
 POST http://localhost:8080/smart-campus-api/v1/sensors/{id}/readings
 it also updates the sensor’s currentValue.
 This ensures: 
● The latest value is always available 
● No extra update request is needed 
● Data stays consistent across endpoints

Question 5.2 Why HTTP 422 is More Semantically Accurate than 404

Question: Why is HTTP 422 often considered more semantically accurate than a standard 404 when the issue is a missing reference inside a valid JSON payload?
Answer:
HTTP 404 Not Found means the request URI does not correspond to anything available on the server at all, indicating a problem at the routing layer. When the client sends a POST /api/v1/sensors request, it is perfectly correct, matching SensorResource. Therefore, a 404 response here would be misleading because the endpoint does exist.

The problem lies in the body of the request, where the roomId attribute does not exist. However, in this case, the endpoint is the right one, and the body is semantically a correct instance of JSON.

For cases like these, the HTTP 422 Unprocessable Entity is specifically designed. It means that although the server recognizes the media type and decodes the entity, it is impossible to execute the commands due to some semantic error in the entity. In this particular situation, the semantic error refers to a problem with the referential integrity constraint; the foreign key refers to a non-existent parent entity. With the use of HTTP 422, the client gets very specific and useful information: Your request reached its destination, your JSON is fine, but you referenced a non-existent room.



Question 5.4 Cybersecurity Risks of Exposing Java Stack Traces 

Question: From a cybersecurity standpoint, explain the risks associated with exposing internal Java stack traces to external API consumers. What specific information could an attacker gather from such a trace?
Presenting unencrypted Java stack traces to outside clients becomes a serious security threat as the Java stack trace gives a detailed description of what is happening inside the application. There are several kinds of useful data that can be obtained from a single Java stack trace.
Identification of technology: It is possible to know what version of the framework and what version of the library is used in the application, e.g., jersey-server-2.32.jar or jackson-databind-2.10.1. With this data at hand, attackers can find out whether there are any bugs in these versions of the software in question using resources like CVE or NVD.
Structure of the program: By knowing names of classes and methods in stack traces, a hacker can get insight into the internal structure of the program. For example, having obtained stack trace com.smartcampus.model.DataStore.getRooms(), an attacker knows that there is a class called DataStore in the software. This means that there is some kind of in-memory storage that can be accessed through proper requests.
Path to Code Execution: The attacker might be able to know about the code paths possible to take, where to generate a stack overflow or when null pointers would appear just by using the stack trace.
The issue has been addressed by GenericExceptionMapper implementation within this project. This implementation catches all the exceptions thrown by the application but not caught by any application logic and logs the complete stack trace in the server log file accessible only to authorized people.

Question 5.5 Why Use JAX-RS Filters for Cross-Cutting Concerns
Question: Why is it advantageous to use JAX-RS filters for cross-cutting concerns like logging, rather than manually inserting Logger.info() statements inside every single resource method?
Cross-cutting concerns are those functionalities that traverse all functionalities within the application, regardless of the specific business logic within each functionality. Logging, authentication, rate limiting, and CORS headers are examples of cross-cutting concerns. Adding cross-cutting concerns within individual resource methods can face several issues.

Consistency and completeness: In cases of manual logging, new endpoints being added require developers to think of their logging processes. Nevertheless, due to human error, each developer may not incorporate the logging process in their code consistently and properly, leading to differences in the way logging is done among various developers in terms of what information is logged and how. In the case of a JAX-RS filter, this needs to be done once, and automatically it applies to all requests and responses.
Separation of concerns: It seems that the code inside the resource methods should encapsulate the business logic associated with fetching a room, checking the validity of the sensors, and adding a reading. Adding the logging functionality inside the resource methods would entail combining infrastructural elements with business logic.
Maintainability: In case a requirement arises to change the format of logging, for instance, by introducing a new field like correlation id or switching to JSON logging, then the resources will have to be manually changed. In contrast, the introduction of the filter allows changing only one class, and changes will be propagated automatically across the entire API.
Exception handling: The filter can retrieve the final HTTP response status code regardless of whether it has been returned via ExceptionMapper classes. Thus, the filter can correctly record whether the HTTP response has either 409 or 500 error codes, although it did not execute any logging itself and threw an exception within resource methods. In our project, LoggingFilter was implemented using the ContainerRequestFilter and ContainerResponseFilter classes.
