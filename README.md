# Real-Time Chat Application

A real-time chat application built with Spring Boot, WebSocket, STOMP, SockJS, and Thymeleaf that enables instant message broadcasting between connected users.

## Features

* Real-time messaging using WebSocket
* STOMP-based message routing
* SockJS support for browser compatibility
* Instant message broadcasting to all connected users
* Lightweight Spring Boot backend
* Simple and responsive chat interface
* Server-side rendering using Thymeleaf

## Tech Stack

### Backend

* Java 21
* Spring Boot
* Spring WebSocket
* STOMP Messaging
* SockJS

### Frontend

* HTML
* CSS
* JavaScript
* Thymeleaf

### Build Tool

* Maven

## Project Architecture

```
src
├── main
│   ├── java
│   │   └── com.chat.app
│   │       ├── config
│   │       │   └── WebSocketConfig.java
│   │       ├── controller
│   │       │   └── chatController.java
│   │       ├── model
│   │       │   └── ChatMessage.java
│   │       └── AppApplication.java
│   │
│   └── resources
│       ├── templates
│       │   └── chat.html
│       ├── static
│       └── application.properties
```

## How It Works

1. Users connect to the WebSocket endpoint:

```
/chat
```

2. Messages are sent to:

```
/app/sendMessage
```

3. Spring processes the message and broadcasts it to:

```
/topic/messages
```

4. All subscribed users receive the message instantly without refreshing the page.

## WebSocket Configuration

### Connection Endpoint

```
/chat
```

### Application Destination Prefix

```
/app
```

### Broker Destination

```
/topic
```

### Messaging Flow

```
Client
   │
   ▼
/app/sendMessage
   │
   ▼
Spring Controller
   │
   ▼
/topic/messages
   │
   ▼
All Connected Clients
```

## Chat Message Model

```java
public class ChatMessage {
    private Long id;
    private String sender;
    private String content;
}
```

## Getting Started

### Prerequisites

* Java 21
* Maven 3.9+
* IDE (IntelliJ IDEA, Eclipse, or VS Code)

### Clone Repository

```bash
git clone <repository-url>
cd Real-time-ChatApp
```

### Build Project

```bash
mvn clean install
```

### Run Application

```bash
mvn spring-boot:run
```

or

```bash
java -jar target/app-0.0.1-SNAPSHOT.jar
```

### Open Browser

```
http://localhost:8080/chat
```

## Future Enhancements

* User authentication with Spring Security
* JWT-based authorization
* Private messaging
* Online user status
* Message timestamps
* Chat history persistence using MySQL
* User profiles
* Group chat support
* Emoji support
* File sharing

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Spring Boot application development
* WebSocket communication
* STOMP messaging protocol
* Publish-Subscribe architecture
* Real-time event-driven systems
* Client-server communication
* Maven project management

## Author
Ayush Pandey

LinkedIn: https://www.linkedin.com/in/ayush-pandey-3522bb309b

GitHub: https://github.com/ayuxx1
