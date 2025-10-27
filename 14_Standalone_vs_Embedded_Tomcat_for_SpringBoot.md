# 14. Pro Guide: Standalone Tomcat vs. Embedded Tomcat (for Spring Boot) 🚀

Mawa, I'm sorry for the previous content. Let's get serious. Nuvvu adigina core question, "Spring Boot lo Tomcat verega, bayata verega undi, enduku ee theda?" అనేది chala, chala important. Top product companies lo interviews ki and real-world projects ki ee understanding absolutely critical.

Ee chapter lo ee confusion ni a to z, crystal clear ga break down cheddam.

### Scene 1: Standalone Tomcat - The Traditional Way 🏰

*   **Concept:** Manam mundu chapters lo matladukunnadi ide. Idi **"Container-First"** approach.
*   **How it works:**
    1.  Manam oka server machine lo Tomcat ni install chestham. Adi oka separate software.
    2.  Mana Java web application ni oka **`.WAR` (Web Archive)** file laaga pack chestham.
    3.  Ee `.WAR` file ni theesukelli, already run avuthunna Tomcat server `webapps` folder lo "deploy" chestham.
*   **Control Panel:** Antha control **`conf/server.xml`** file lone untundi. Port marchali anna, threads penchali anna, SSL add cheyyali anna, manam ee XML file ni edit chesi, server ni restart cheyyali.

**Analogy:** Idi oka pedda apartment complex (Tomcat Server) kattesi, daanilo mana family (`.WAR` file) ni oka flat lo pettadam laantidi. Apartment rules anni (`server.xml`) building management chusukuntundi.

---

### Scene 2: Spring Boot & Embedded Tomcat - The Modern Way 🚀

*   **Concept:** Idi **"Application-First"** approach.
*   **How it works:**
    1.  Manam Spring Boot tho application create chesinappudu, `spring-boot-starter-web` dependency ni add chestham.
    2.  Ee starter, thanatho paatu **`tomcat-embedded.jar`** ane oka library ni thechukuntundi. Ante, ippudu **Tomcat server mana application lona oka library aypoyindi!**
    3.  Manam application ni build chesthe, adi oka single **`.JAR` (Java Archive)** file ga pack avuthundi. Ee JAR file lona mana code, dependencies, **AND** Tomcat server... antha undi!
    4.  Ee single `.JAR` file ni run cheyyadaniki manam `java -jar my-app.jar` ane command vadatham. Appudu, mana application eh thanaki kavalsina Tomcat server ni lona **programmatically start chesukuntundi**.

**Analogy:** Ippudu manam apartment theesukovatledu. Maname oka chinna **container home** (`.JAR` file) ni build chesukunnam. Ee home lona mana family (code), furniture (libraries), **AND** power generator (Embedded Tomcat) antha undi. Ekkadiki vellina, ee single box theesukellithe chalu.

---

### The Million-Dollar Question: Where is `server.xml`? 🤯

**Answer:** Spring Boot's embedded Tomcat lo **`server.xml` ane file undadu.**

Spring Boot, `TomcatServletWebServerFactory` ane oka magic class tho, Tomcat `Server`, `Service`, `Connector`, `Engine` lanti anni components ni **Java code tho lona create chestundi**. Adi XML file ni chadavadu.

### The New Control Panel: `application.properties` & Java Config ⚙️

Mari configuration ela? Rendu வழிகள் (ways) unnay.

#### 1. The Easy Way: `application.properties` / `application.yml`

90% of common configurations ni, Spring Boot manaki properties roopam lo isthundi.

| Standalone `server.xml` (`<Connector>`) | Embedded `application.properties` | Explanation |
| :--- | :--- | :--- |
| `port="9090"` | `server.port=9090` | Server port |
| `path="/my-api"` in `<Context>` | `server.servlet.context-path=/my-api` | Application context path |
| SSL attributes | `server.ssl.key-store=...` etc. | HTTPS/SSL configuration |
| `maxThreads`, `acceptCount` etc. | `server.tomcat.threads.max=200` | Tomcat thread pool tuning |
| `accesslog.enabled` on `<Valve>` | `server.tomcat.accesslog.enabled=true` | Access log enable cheyyadaniki |

#### 2. The Pro Way: `WebServerFactoryCustomizer` (for 100% Control)

`application.properties` lo leni oka advanced configuration (e.g., oka custom Valve add cheyyadam) kavali anukunte? Appudu manam Java code tho direct ga Tomcat ni customize cheyochu.

```java
import org.apache.catalina.valves.RemoteIpValve;
import org.springframework.boot.web.embedded.tomcat.TomcatServletWebServerFactory;
import org.springframework.boot.web.server.WebServerFactoryCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class TomcatCustomizerConfig {

    @Bean
    public WebServerFactoryCustomizer<TomcatServletWebServerFactory> tomcatCustomizer() {
        // Ikkada manaki full control untundi!
        return factory -> {
            // Example: Add a custom Valve, just like in server.xml
            RemoteIpValve remoteIpValve = new RemoteIpValve();
            remoteIpValve.setRemoteIpHeader("x-forwarded-for");
            remoteIpValve.setProtocolHeader("x-forwarded-proto");

            factory.addEngineValves(remoteIpValve);

            // Example: Modify the connector
            factory.addConnectorCustomizers(connector -> {
                connector.setProperty("relaxedQueryChars", "|{}[]");
            });
        };
    }
}
```
Ee `WebServerFactoryCustomizer` bean tho, manam `server.xml` lo chese prathi pani Java code tho cheyochu. **This is the level of control product companies look for.**

### Summary: Standalone vs. Embedded

| Feature | Standalone Tomcat | Embedded Tomcat (Spring Boot) |
| :--- | :--- | :--- |
| **Deployment Unit** | `.WAR` file | Self-contained `.JAR` file |
| **Server** | Pre-installed on machine | A library inside your `.JAR` |
| **Configuration** | XML-based (`conf/server.xml`) | Property-based (`application.properties`) & Code-based (`WebServerFactoryCustomizer`) |
| **How to Run** | Deploy `.WAR` to running server | `java -jar my-app.jar` |
| **Philosophy** | Container-First | Application-First |

Ippudu meeku ee theda clear ga aartham ayyindi anukuntunna, mawa. Ee foundation tho manam inka advanced topics loki veldam.

---
**Previous Topic:** [13. WebSockets in Tomcat ↔️](./13_WebSockets_in_Tomcat.md)
**Next Topic (Pro Series):** [20. Pro Guide: Performance Tuning - Connectors, Executors & Advanced I/O ⚡](./20_Pro_Performance_Advanced_IO_and_sendfile.md)
