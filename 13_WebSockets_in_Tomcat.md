# 13. WebSockets in Tomcat ↔️

Hello real-time developers! ⚡ Manam ippati varaku request-response model (client aduguthundi, server chepthundi) gurinchi matladukunnam. Kani, modern web lo, server kuda thana sonthaga client ki data pampalsina avasaram undi (e.g., live cricket scores, chat messages, stock price updates). Ee real-time, two-way communication kosam vachina technology eh **WebSocket**.

### WebSocket ante enti? 🤔

Traditional HTTP anedi oka one-way road laantidi. Client adigithe gani server matladadu. And prathi sari kotha connection create chesukovali.

**WebSocket** anedi oka **two-way super-highway** 🛣️.
*   Client and server madhya, oka **single, permanent connection** open avuthundi.
*   Ee connection open ga unnantha varaku, **client server ki pampochu, server client ki pampochu**, eppudante appudu, evaru adagakkarledu. This is called **full-duplex communication**.

### Tomcat's Native WebSocket Support 💪

Good news! Tomcat 7 nunchi, **Tomcat ki native (built-in) WebSocket support undi**. Tomcat 10.1, **Jakarta WebSocket 2.1** specification ni implement chestundi. Ante, manam extra libraries em add cheyyakkarledu, Tomcat eh antha chusukuntundi.

### How to Build a WebSocket in Tomcat? 👨‍💻

Tomcat lo WebSocket communication handle chese server-side component ni **Endpoint** antaru. Manam oka simple Java class ni oka Endpoint ga cheyyochu. The easiest way is using annotations.

#### The Magic of Annotations ✨

Manam oka simple POJO (Plain Old Java Object) create chesi, daaniki konni annotations pedithe chalu, Tomcat daanini oka WebSocket endpoint ga recognize chestundi.

**Example: A Simple Echo Endpoint**
Ee endpoint, client em message pampisthe, daanike "Echo: " ani add chesi, venakki pampisthundi.

```java
import jakarta.websocket.OnClose;
import jakarta.websocket.OnError;
import jakarta.websocket.OnMessage;
import jakarta.websocket.OnOpen;
import jakarta.websocket.Session;
import jakarta.websocket.server.ServerEndpoint;
import java.io.IOException;

// 1. Ee class oka WebSocket endpoint ani cheppadaniki
@ServerEndpoint("/echo")
public class EchoEndpoint {

    // 2. Client connect ayinappudu ee method call avuthundi
    @OnOpen
    public void onOpen(Session session) {
        System.out.println("Client connected: " + session.getId());
    }

    // 3. Client nunchi message vachinappudu ee method call avuthundi
    @OnMessage
    public String onMessage(String message, Session session) {
        System.out.println("Received message: " + message);
        // Client ki message venakki pampadam
        return "Echo: " + message;
    }

    // 4. Client disconnect ayinappudu ee method call avuthundi
    @OnClose
    public void onClose(Session session) {
        System.out.println("Client disconnected: " + session.getId());
    }

    // 5. Emaina error vasthe ee method call avuthundi
    @OnError
    public void onError(Throwable t) {
        t.printStackTrace();
    }
}
```

#### Breakdown of the Annotations:
*   `@ServerEndpoint("/echo")`: Idi asalu main annotation. Ee class `/echo` ane URL path lo WebSocket connections kosam wait chestundi ani Tomcat ki chepthundi.
*   `@OnOpen`: Connection open ayinappudu.
*   `@OnMessage`: Message vachinappudu.
*   `@OnClose`: Connection close ayinappudu.
*   `@OnError`: Error vachinappudu.

#### How to Deploy?

Super simple! Ee Java class ni mee webapp lo (`WEB-INF/classes`) pedithe chalu. **No `web.xml` configuration needed!** Tomcat startup lo, mee application ni scan chesi, `@ServerEndpoint` unna anni classes ni automatically discover chesi, deploy chestundi.

### How to Connect from the Browser (Client-side)? 🌐

Client (e.g., a web page with JavaScript) ee endpoint ki ila connect avuthundi:

```javascript
// ws:// for non-secure, wss:// for secure (SSL)
let socket = new WebSocket("ws://localhost:8080/my-webapp/echo");

// Connection open ayinappudu
socket.onopen = function(event) {
  console.log("Connected to the server!");
  // Server ki message pampadam
  socket.send("Hello from the client!");
};

// Server nunchi message vachinappudu
socket.onmessage = function(event) {
  console.log("Server says: " + event.data);
};

// Connection close ayinappudu
socket.onclose = function(event) {
  console.log("Disconnected from the server.");
};
```
Adhi matter! Ee basics tho meeru Tomcat lo powerful real-time applications (chats, notification systems, live dashboards) build cheyyochu.

Ee chapter tho manam Tomcat user guide lo unna major topics anni cover chesam! You've come a long way! 🏆

---
**Previous Topic:** [12. Serving Content: JSP & Default Servlet 📄](./12_Serving_Content_JSP_and_DefaultServlet.md)
**You have completed the extended guide! Congratulations!** 🎉
