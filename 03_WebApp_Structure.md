# 3. WebApp Structure 🏗️

Hey builders! 👷‍♂️ Manam ippudu asalu construction start cheddam. Ante, oka standard Java web application ni ela build cheyyali, daani structure (nirmanam) ela undalo chuddam. Tomcat ki aartham ayyeలా manam mana files ni organize cheyyali. Ee structure ni **Servlet Specification** define chestundi.

### Web Application ante enti? 🤔

Servlet Specification prakaram, web application ante konni static files (HTML, CSS, images), dynamic content (Servlets, JSPs), and other resources (libraries) kalisina oka collection. Ee collection antha oka specific URL path (`/my-awesome-app`) lo run avuthundi.

### The Standard Directory Layout - The Blueprint! 📐

Oka standard Maven/Gradle project lo, mana webapp source code ee kindha cheppina structure lo untundi. Ee blueprint follow aithe, life chala easy aipothundi!

```
my-awesome-app/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/mycompany/app/
│       │       └── MyServlet.java   <-- Mana Java code ikkada
│       └── webapp/
│           ├── index.html           <-- Mana static HTML, CSS, JS files
│           ├── images/
│           │   └── logo.png
│           └── WEB-INF/             <-- THE MOST IMPORTANT FOLDER!
│               ├── web.xml          <-- The heart of the webapp ❤️
│               └── lib/
│                   └── my-library.jar <-- Dependency JAR files
└── pom.xml                          <-- Maven build file
```

Ee project ni build chesinappudu (`mvn package`), Maven ee files anni theesukuni, oka deployable structure ga marchustundi.

### The Deployed Structure - How Tomcat Sees It 👀

Tomcat `webapps` folder lo mana application ee kindha cheppina roopam lo untundi (or a `.war` file which is just a zip of this structure).

```
my-awesome-app/
├── index.html
├── images/
│   └── logo.png
└── WEB-INF/
    ├── web.xml
    ├── classes/
    │   └── com/mycompany/app/
    │       └── MyServlet.class  <-- Compiled Java code
    └── lib/
        └── my-library.jar
```

Ippudu main parts gurinchi matladukundam.

#### Public Area (Root Directory)

*   `webapp` source folder lo unna `index.html`, `images/`, etc., lanti files anni **public** ga access cheyochu.
*   Ante, user browser lo `http://.../my-awesome-app/index.html` ani direct ga type chesi chudochu.

#### `WEB-INF/` - The Private Locker! 🔐

Idi chala special folder.
*   **Golden Rule:** Ee folder lona unna files ni user **direct ga access cheyaledu**. For example, `http://.../my-awesome-app/WEB-INF/web.xml` ani try chesthe, **404 Not Found** error vastundi.
*   **Why?** Security kosam! Mana application configuration, Java code, libraries anni bayataki kanipisthe dangerous kada? So, Tomcat ee folder ni protect chestundi.

#### Inside the Locker:

1.  **`web.xml` - The Deployment Descriptor**
    *   Idi mana web application ki brain 🧠 laantidi.
    *   Mana app gurinchi antha information ikkade untundi.
    *   **Em untundi deentlo?**
        *   Servlet declarations (`<servlet>`) and mappings (`<servlet-mapping>`).
        *   Filter declarations and mappings.
        *   Listener configurations.
        *   Welcome files list (e.g., `index.html`).
        *   Security constraints.
    *   **Note:** Modern apps lo (`Servlet 3.0+`), manam `web.xml` badulu Java annotations (`@WebServlet`, `@WebFilter`) kuda vadachu. Kani, `web.xml` undatam anedi oka standard practice.

2.  **`/WEB-INF/classes/`**
    *   Mana `src/main/java` lo unna Java files anni compile ayyaka, `.class` files ga ee folder loki vasthayi. Mana servlets, listeners, and other Java code antha ikkade untundi.

3.  **`/WEB-INF/lib/`**
    *   Mana project ki kavalsina external libraries (JAR files), for example, Spring Framework JARs, database drivers, etc., anni ee folder lo pettali. Tomcat ee libraries ni automatically mana application classpath ki add chestundi.

### WAR File - The Suitcase! 🧳

Mana application ni deploy cheyyadaniki, ee entire deployed directory structure ni oka `.zip` file laaga pack chestham. Daanike manam `.war` (Web Application Archive) ani peru pettam.

Ee `.war` file ni theesukelli Tomcat `webapps` directory lo paste chesthe chalu, Tomcat daanini automatically unzip chesi (explode chesi), application ni run cheyyadam start chestundi.

That's it! Ee structure follow aithe, mee application ye Servlet Container lo ayina pani chestundi. Next, manam Tomcat lo classloading ela pani chestundo, ee `lib` and `classes` folders ela use avuthayo chuddam.

---
**Previous Topic:** [2. Tomcat Architecture Deep Dive 🏛️](./02_Tomcat_Architecture_Deep_Dive.md)
**Next Topic:** [4. Classloading in Tomcat 🤓](./04_Classloading_in_Tomcat.md)
