# 11. Servlets, Filters, and the World of `web.xml`! 🏛️

Hey bro! 👋 Spring Security వెనుక ఉన్న magic antha ardham kavali ante, manam ee chapter ni chala jagrathaga chadavali. Ee chapter lo, manam Tomcat lo oka web application యొక్క "atma" (soul) lanti `web.xml` file gurinchi matladukundam. Official documentation prakaram, idi chala important!

As per the Servlet API Specification, a web application is a collection of servlets, JSPs, HTML files, and other resources. Vaatini anni kalipi oka standard structure lo pedithe, Tomcat daanini run chestundi. Let's see how!

### The "Standard Directory Layout" - App ki correct address! 🗺️

Official docs prakaram, prathi web app ki oka standard layout undali. Appudu Tomcat easy ga ardham chesukuntundi. Ee structure chala important:

```
/ (Your App's Root)
├── index.html
├── styles.css
├── images/
│   └── logo.png
└── WEB-INF/
    ├── web.xml         <-- Mana Hero of this chapter!
    ├── classes/
    │   └── com/
    │       └── myapp/
    │           └── MyServlet.class
    └── lib/
        └── some-library.jar
```

*   **`/` (Root)**: Ikkada mana HTML, JSP, CSS, and images untayi. User direct ga access cheyagalige files anni ikkade.
*   **`/WEB-INF/`**: Idi chala secret place! 😉 Ee folder lo unna files ni client direct ga access cheyaledu. Idi mana application ki "backstage" laantidi.
*   **`/WEB-INF/web.xml`**: Deenine **Web Application Deployment Descriptor** antaru. Official docs lo deeniki chala power undi. App lo em servlets unnayi, em filters unnayi, anni ee file lone define chestham.
*   **`/WEB-INF/classes/`**: Mana custom Java classes, like servlets, anni ikkada untayi. Package structure maintain cheyali.
*   **`/WEB-INF/lib/`**: Mana app ki kavalsina 3rd-party libraries (JAR files) anni ikkada pettali.

### The `web.xml` Deep Dive - The App's Brain! 🧠

Spring Boot raka mundu, `web.xml` eh antha. Ippatiki kuda, deeni concept telusukunte, Spring internals chala easy ga ardham avuthayi. Ee XML file lo manam servlets and filters ni register chestham.

#### ServletContext: The Application's Universe ✨

`web.xml` gurinchi matlade mundu, oka chinna but powerful concept undi: **ServletContext**.

Simple ga cheppalante, `ServletContext` anedi oka application ki "universe" laantidi. Tomcat, prathi web app ki oka `ServletContext` object ni create chestundi. Ee object, app antha share cheskune information ni store chestundi (global data). Also, it's the bridge between our servlets and the container (Tomcat).

#### Registering a Servlet - Request ki Responder! 🗣️

Official docs prakaram, oka servlet ni Tomcat ki teliyali ante, manam `web.xml` lo register cheyali.

```xml
<!-- /WEB-INF/web.xml -->

<web-app>

  <!-- Step 1: Servlet Definition -->
  <servlet>
    <servlet-name>MyCoolServlet</servlet-name>
    <servlet-class>com.myapp.MyCoolServlet</servlet-class>
  </servlet>

  <!-- Step 2: Servlet Mapping -->
  <servlet-mapping>
    <servlet-name>MyCoolServlet</servlet-name>
    <url-pattern>/hello</url-pattern>
  </servlet-mapping>

</web-app>
```

1.  **`<servlet>` tag**: Ikkada manam servlet ki oka peru (`servlet-name`) isthamu and daani full class path (`servlet-class`) cheptham.
2.  **`<servlet-mapping>` tag**: Ikkada, manam paina define chesina servlet ni, oka URL (`url-pattern`) ki map chestham. Ante, user `http://localhost:8080/myapp/hello` ani adigithe, `MyCoolServlet` run avvali ani cheptunnam.

#### Registering a Filter - The Bouncer at the Door! 💂

Filters are the bodyguards of our application. Avi request servlet ki velle mundu, and response client ki velle taruvatha, work chestayi. Spring Security antha filters meede nadustundi!

```xml
<!-- /WEB-INF/web.xml -->

<web-app>

  <!-- ... (servlet definitions) ... -->

  <!-- Step 1: Filter Definition -->
  <filter>
    <filter-name>MyLoggingFilter</filter-name>
    <filter-class>com.myapp.MyLoggingFilter</filter-class>
  </filter>

  <!-- Step 2: Filter Mapping -->
  <filter-mapping>
    <filter-name>MyLoggingFilter</filter-name>
    <url-pattern>/*</url-pattern> <!-- All requests -->
  </filter-mapping>

</web-app>
```

1.  **`<filter>` tag**: Servlet laage, filter ki kuda oka peru (`filter-name`) and class path (`filter-class`) isthamu.
2.  **`<filter-mapping>` tag**: Ikkada, aa filter ni ఏ URLs ki apply cheyalo cheptham. `/*` ante, anni requests ki ee filter apply avvali ani ardham.

So, ippudu em jarugutundi? User `/hello` ki request chesthe:
`Request` -> `MyLoggingFilter` -> `MyCoolServlet` -> `MyLoggingFilter` -> `Response`

This is called a **filter chain**. Spring Security lo ide core concept! Okadani taruvatha okati, chala filters untayi.

Ee `web.xml` concepts ardham chesukunte, Spring Boot lo `@WebServlet`, `@WebFilter`, and `FilterRegistrationBean` lanti annotations ela work avuthayo anedi chala clear ga telustundi. Avi anni, ee XML configuration ki modern Java-based alternative anamata!

That's it for this chapter, bro! Ee foundation tho, manam munduku velle కొలदी, inka advanced topics ni easy ga crack cheyochu! 💪

---
**Previous Topic:** [10. Logging in Tomcat 📝](./10_Logging_in_Tomcat.md)
**Next Topic:** [12. Serving Content: JSP and DefaultServlet 📄](./12_Serving_Content_JSP_and_DefaultServlet.md)
