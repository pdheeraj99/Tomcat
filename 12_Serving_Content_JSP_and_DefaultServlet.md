# 12. Serving Content: JSP & Default Servlet 📄

Hello content kings! 👑 Mana web applications lo manam content ni rendu rakalu ga serve chestham: **Dynamic** (prathi sari maaruthu untundi, like user profile page) and **Static** (prathi sari okate laaga untundi, like a logo image or a CSS file). Ee rendu rakala content ni Tomcat ela handle chestundo ee chapter lo chuddam.

---

### Part 1: JSP - The Dynamic Page Builder 🎨

Manam dynamic HTML ni generate cheyyadaniki Servlets vadachu. Kani, Servlet Java code lo `out.println("<html><body>...")` ani HTML antha rayadam chala kashtam and chiraaku. Ee problem ki solution eh **JSP (Jakarta Pages)**.

*   **What is JSP?** JSP ante oka HTML file, daanilona manam madhya madhyalo Java code rayochu. Chala simple!
    ```jsp
    <!-- a_simple_page.jsp -->
    <html>
      <body>
        <h1>Hello World!</h1>
        <p>The time on the server is: <%= new java.util.Date() %></p>
      </body>
    </html>
    ```

*   **The Magic Behind JSP: Jasper 2 Engine ✨**
    Tomcat, JSP files ni direct ga browser ki pampinchadu. Daaniki Java code aartham kaadu kada? So, Tomcat lona **Jasper 2** ane oka special engine untundi. Adi ee kindha cheppina magic chestundi:
    1.  **Translation:** First time oka JSP file ki request vachinappudu, Jasper aa `.jsp` file ni theesukuni, daanini oka **Java Servlet source file (`.java`)** ga translate chestundi. Yes, JSP anedi cuối cùng oka Servlet eh!
    2.  **Compilation:** Taruvatha, Jasper aa Java file ni theesukuni, daanini oka normal **Java class file (`.class`)** ga compile chestundi.
    3.  **Execution:** Finally, Tomcat aa compile ayina servlet ni, oka normal servlet laage run chestundi.

    Next time ade JSP ki request vasthe, Tomcat ee steps anni skip chesi, direct ga already compile ayina servlet ni run chestundi. Anduke first request konchem slow ga untundi!

---

### Part 2: The Default Servlet - The Unsung Hero 🦸

Mari static files (HTML, CSS, images, JS) ni evaru serve chestaru? Ee pani cheyyadanike Tomcat lo oka built-in servlet undi. Daani pere **Default Servlet**.

*   **Who is this?** Default Servlet anedi Tomcat tho vachina oka special servlet. Prathi webapp lo, by default, idi `url-pattern="/"` ki map ayyi untundi.
*   **Its Job:** Its main job is to serve static resources from your web application's root directory.
*   **How it works?** Oka request vachinappudu, Tomcat first aa request URL ni mee `web.xml` lo unna anni servlet mappings tho check chestundi. Ekkada match avvakapothe, **last resort ga**, aa request ni Default Servlet ki pampisthundi. Default Servlet, aa URL path ni oka file path laaga theesukuni, aa file ni webapp root nunchi serve chestundi.

#### Special Features of Default Servlet:

1.  **Welcome Files:** Manam `http://.../my-app/` ani directory peru matrame isthe, Default Servlet `web.xml` lo define chesina `<welcome-file-list>` (e.g., `index.html`, `index.jsp`) lo vethiki, aa file ni serve chestundi.

2.  **Directory Listings:** Oka vela welcome file lekapothe, and manam configuration lo enable chesthe, Default Servlet aa directory lo unna files anni oka list laaga chupisthundi.
    *   **Security Warning!** 🚫 Ee feature development lo okay, kani **production lo absolutely disable cheyyali**. Leka pothe mee app source code antha bayataki kanipinche chance undi.
    *   **How to control?** `conf/web.xml` file lo `DefaultServlet` definition lona, `listings` ane init parameter `false` ki set chesi untundi.

```xml
<!-- In conf/web.xml -->
<servlet>
    <servlet-name>default</servlet-name>
    <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
    ...
    <init-param>
        <param-name>listings</param-name>
        <param-value>false</param-value>
    </init-param>
    ...
</servlet>
```

Tomcat lo content serving anedi ee rendu pillars meedha nadusthundi. Jasper, JSPs ni servlets ga marchi dynamic content isthe, Default Servlet silent ga static content antha chusukuntundi.

Next, manam modern web feature ayina WebSockets gurinchi matladukundam!

---
**Previous Topic (Pro Series):** [21. Pro Security: Critical Valves & Filters 🛡️](./21_Pro_Security_Critical_Valves_and_Filters.md)
**Next Topic:** [13. WebSockets in Tomcat ↔️](./13_WebSockets_in_Tomcat.md)
