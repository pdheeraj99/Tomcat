# 23. Pro Spring Boot: Packaging JAR vs. WAR 📦

Mawa, Spring Boot default ga manaki self-contained, executable `.JAR` file isthundi. "Build once, run anywhere" ane philosophy tho, microservices ki and cloud deployments ki idi perfect. Kani, chala established companies lo, application servers (like Tomcat, WebSphere) ni manage cheyyadaniki oka separate operations team untundi. Vaallu ippatiki `.WAR` files ni deploy chese traditional model ne follow avutharu.

So, mana Spring Boot application ni ee traditional world lo deploy cheyyadaniki ready cheyyadam manaki theliyali. Let's learn how to switch between JAR and WAR packaging.

---

### The Default: Executable JAR Packaging 🚀

Normal ga, mana `pom.xml` (Maven lo) ila untundi:
```xml
<!-- pom.xml -->
<groupId>com.mycompany</groupId>
<artifactId>my-awesome-app</artifactId>
<version>0.0.1-SNAPSHOT</version>
<!-- By default, packaging is 'jar' -->
<packaging>jar</packaging>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    ...
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```
`spring-boot-maven-plugin` ane hero, mana code, libraries, and **embedded Tomcat** ni antha kalipi, oka executable fat `.JAR` file ga create chestundi.

---

### Switching to WAR Packaging - 3 Simple Steps 🛠️

Mana application ni a standalone Tomcat server lo deploy cheyyadaniki `.WAR` file ga marchali anukunte, ee 3 steps follow avvali.

#### Step 1: Change Packaging in `pom.xml`

First, `pom.xml` lo `<packaging>` tag ni `jar` nunchi `war` ki marchandi.
```xml
<packaging>war</packaging>
```

#### Step 2: Mark Embedded Tomcat as "Provided"

`.WAR` file ni manam a standalone Tomcat lona deploy chestham, daaniki a thana sontha Tomcat undi. So, mana `.WAR` file lona inko Tomcat (embedded) undalsina avasaram ledu. Ala unte conflict vastundi.

So, manam Maven ki chepthunnam, "Hey, `spring-boot-starter-tomcat` anedi development and testing kosam matrame. Final `.WAR` file lo deenini pettaku, endukante server (standalone Tomcat) a deenini 'provide' chestundi."

Ee pani cheyyadaniki, `spring-boot-starter-web` dependency loni embedded tomcat ni `provided` scope lo pettali.
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Add this new dependency -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
```

#### Step 3: Extend `SpringBootServletInitializer`

Standalone Tomcat, mana Spring Boot application ni a ela start cheyyalo thelusukovadaniki, daaniki oka entry point kavali. Normal `.JAR` lo `main()` method untundi. `.WAR` lo, a servlet container tho matladadaniki manam `SpringBootServletInitializer` ane oka helper class ni vadatham.

Mana main Application class ni ee class tho extend chesi, `configure` method ni override cheyyali.

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

@SpringBootApplication
public class MyAwesomeAppApplication extends SpringBootServletInitializer {

    // Ee method WAR deployment kosam
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(MyAwesomeAppApplication.class);
    }

    // Ee main method, executable JAR/WAR (local testing) kosam
    public static void main(String[] args) {
        SpringApplication.run(MyAwesomeAppApplication.class, args);
    }
}
```
That's it! Ee 3 changes chesi, ippudu meeru `mvn clean package` run chesthe, `target/` folder lo meeku `my-awesome-app-0.0.1-SNAPSHOT.war` ane file create avuthundi.

Ee `.WAR` file ni theesukelli, mee standalone Tomcat `webapps` folder lo paste chesthe, adi normal web application laaga deploy aypothundi!

### Summary: JAR vs. WAR

| Feature | Executable JAR | Deployable WAR |
| :--- | :--- | :--- |
| **Server** | Embedded (comes with the app) | Standalone (app is deployed into it) |
| **Packaging** | `jar` | `war` |
| **Tomcat Dependency** | `compile` scope (default) | `provided` scope |
| **Initializer** | Just `main()` method | Extends `SpringBootServletInitializer` |
| **How to Run** | `java -jar app.jar` | Copy `.war` to `tomcat/webapps` |
| **Best For** | Microservices, Cloud, Simplicity | Traditional Enterprise, Legacy systems |

Oka pro developer ga, ee rendu packaging methods meedha meeku full control undali. Appudu meeru ye environment lo ayina mee application ni confidently deploy cheyagalaru.

---
**Previous Topic (Pro Series):** [22. Pro Clustering: DeltaManager vs. BackupManager 🔄](./22_Pro_Clustering_DeltaManager_vs_BackupManager.md)
**End of the Final Pro-Level Guide! You are now a Tomcat & Spring Boot Integration Master!** 🏆
