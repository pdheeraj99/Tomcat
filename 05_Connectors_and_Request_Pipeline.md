# 5. Connectors and Request Pipeline 🚚

Hello voyagers! 🗺️ Mana web application ki request ane parcel client daggara start ayyi, mana code (Servlet) daggara end avuthundi. Ee madhyalo adi chese prayanam (journey) gurinchi telusukundam. Ee journey lo main hero lu **Connectors** and the container's **Pipeline**. So, let's track the request! 📍

### Connectors - The Gateway to Tomcat 🚪

Manam architecture chapter lo `Connector` ante receptionist anukunnam. Ippudu konchem deep ga chuddam.

*   **Official Role:** A `Connector` listens for connections on a specific TCP port. It accepts the raw network data from the client, parses the protocol (like HTTP/1.1), and creates the `HttpServletRequest` and `HttpServletResponse` objects that our Java code can understand.
*   **Simple gaa cheppalante:** Idi oka translator laantidi. Client matlade network basha ni, mana Servlet matlade Java basha loki convert chestundi.

Tomcat lo chala rakala connectors untayi, but manam ekkuvaga ee rendu vadatham:
1.  **HTTP Connector:** Standalone Tomcat run chestunappudu, browser nunchi direct ga vachina HTTP requests ni handle cheyyadaniki idhi vadatham (e.g., on port `8080`).
2.  **AJP Connector:** Tomcat ni Apache HTTP Server (`httpd`) lanti web server venaka run chestunappudu, aa web server tho matladadaniki **Apache JServ Protocol (AJP)** vadatharu. Idi HTTP kanna konchem more efficient.

### The Request Pipeline - The Assembly Line 🏭

Connector request ni `HttpServletRequest` object ga marchina taruvatha, aa request ni `Engine` ki pass chestundi. Ikkada nunchi asalu pipeline start avuthundi.

Request, mana webapp (`Context`) ki reach ayye mundu, adi container hierarchy (`Engine` -> `Host` -> `Context`) ni daati vellali. Prathi stage lo, Tomcat konni internal checks and processing steps ni run chestundi. Ee processing steps ne **Valves** antaru.

### Valves - The Container's Quality Checks ✅

*   **What are Valves?** Valves are Tomcat-specific interceptors. Ivvi Servlet `Filter`s laage pani chestayi, kani major difference enti ante, **Valves container level lo pani chestayi**, Filters webapp level lo pani chestayi.
*   **A Valve's job:** A Valve can intercept an incoming request, modify it, and can even stop the processing and generate a response directly.

Ee Valves, manam configure chesina container ki attach ayyi untayi. The pipeline execution order is:
1.  **Engine Valves:** First, `Engine` ki attach ayina Valves anni run avuthayi. Ivvi server lo unde anni webapps ki apply avuthayi.
2.  **Host Valves:** Taruvatha, aa request ye `Host` ki vellalo decide ayyaka, aa `Host` ki attach ayina Valves run avuthayi.
3.  **Context Valves:** Finally, aa `Host` lo ye `Context` (webapp) ki vellalo decide ayyaka, aa `Context` ki attach ayina Valves run avuthayi.

Only after all these container-level Valves are successfully processed, the request is finally handed over to our web application's `Filter` chain.

#### Famous Valves:

*   **`AccessLogValve`:** Prathi request gurinchi details (IP, URL, time) ni oka log file lo rasthundi. Idi chala useful for analytics and debugging.
*   **`RemoteAddrValve`:** Particular IP addresses nunchi vachina requests ni block or allow cheyyadaniki use avuthundi. A basic firewall laantidi.

### The Complete Journey - A to Z Flow 🌊

Let's summarize the entire journey of a request:

`Client sends HTTP Request`
`↓`
`Connector listens on a port (e.g., 8080), accepts the connection`
`↓`
`Connector parses HTTP, creates Request & Response objects`
`↓`
`Request is passed to the Engine`
`↓`
`Engine's attached Valves execute`
`↓`
`Engine routes request to the correct Host`
`↓`
`Host's attached Valves execute`
`↓`
`Host routes request to the correct Context (our webapp!)`
`↓`
`Context's attached Valves execute`
`↓`
`------------------ Container Boundary ------------------`
`↓`
`Request enters our WebApp's Filter Chain`
`↓`
`Request reaches our Servlet's service() method`
`↓`
`Response is generated and goes back in the reverse path!`

Ee flow aartham aithe, server-level concerns (like logging, IP blocking) ni `Valves` tho, application-level concerns (like authentication) ni `Filters` tho ela separate cheyyalo meeku oka clear idea vastundi.

Next, manam container-level security ni Realms tho ela implement chestaro chuddam!

---
**Previous Topic:** [4. Classloading in Tomcat 🤓](./04_Classloading_in_Tomcat.md)
**Next Topic:** [6. Container Security with Realms 🔐](./06_Container_Security_with_Realms.md)
