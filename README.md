# SpringBootWebSocket

Real-time messaging application built with **Spring Boot** and **WebSocket/STOMP** for low-latency bidirectional communication between clients and server.

---

## 🚀 Features

- Real-time client-server communication
- WebSocket + STOMP messaging
- Publish/Subscribe architecture
- Event-driven messaging flow
- Lightweight and scalable backend
- REST + WebSocket integration
- Simple WebSocket broker configuration

---

## 🛠 Tech Stack

- Java
- Spring Boot
- Spring WebSocket
- STOMP Protocol
- Maven
- WebSockets
- SockJS

---

## 📂 Architecture

```text
Client ↔ WebSocket Endpoint ↔ STOMP Broker ↔ Spring Boot Backend
```

---

## ⚡ Getting Started

### Clone Repository

```bash
git clone https://github.com/shubham230523/SpringBootWebSocket.git
cd SpringBootWebSocket
```

### Run Application

Using Maven Wrapper:

```bash
./mvnw spring-boot:run
```

Or using Maven:

```bash
mvn spring-boot:run
```

---

## 🔌 WebSocket Flow

1. Client connects to WebSocket endpoint
2. STOMP session is established
3. Clients subscribe to topics
4. Server broadcasts messages in real time

---

## 📡 Example Endpoints

```text
/ws                 -> WebSocket endpoint
/topic/messages     -> Subscribe channel
/app/sendMessage    -> Publish message
```

---

## 🧠 Key Concepts

- Full-duplex communication
- Real-time event streaming
- Publish/Subscribe messaging
- Asynchronous communication
- WebSocket session handling

---

## 📦 Use Cases

- Real-time chat applications
- Live notifications
- Multiplayer systems
- Trading dashboards
- Collaborative applications
- IoT event streaming

---

## 📚 Learning Outcomes

- Spring Boot WebSocket configuration
- STOMP messaging integration
- Real-time backend architecture
- Event-driven communication systems
- Low-latency message broadcasting

---

## 🏷 Topics

```text
spring-boot websocket stomp real-time messaging java websocket-server sockjs pubsub event-driven
```

---

## 📄 License

This project is open-source and available under the MIT License.
