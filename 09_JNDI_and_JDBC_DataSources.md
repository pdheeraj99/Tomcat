# 9. JNDI and JDBC DataSources 🗄️

Hello data masters! 💾 Mana web applications chala varaku database tho matladuthayi. Kani, database connection details (URL, username, password) ni direct ga mana Java code lo pettadam anedi chala **bad practice**. Enduku? Configuration maristhe, code antha malli compile cheyyali! Ee problem ni solve cheyyadanike Tomcat manaki **JNDI** ane oka powerful feature isthundi.

### JNDI ante enti? - The Phonebook of the Server 📖

**JNDI** stands for **Java Naming and Directory Interface**. Peru chala peddaga unna, pani chala simple.

*   **Simple gaa cheppalante:** JNDI anedi mana server ki oka **phonebook** laantidi. Manam ee phonebook lo "Naa database peru `jdbc/myDB`, daani details ivi..." ani register chestham.
*   Mana application ki eppudu database connection kavali anukunte, adi direct ga database tho matladadu. Adi JNDI (phonebook) daggarki velli, "Hello, `jdbc/myDB` details ivvu" ani aduguthundi. JNDI aa details isthundi.

**The Superpower 💪:** Manam రేపు database password maristhe, manam application code ni touch cheyyakkarledu. Just server lo unna phonebook (JNDI configuration) lo update chesthe chalu! This is called **decoupling** (vidagottadam).

### JDBC DataSource - The Connection Manager 🤵

JNDI lo manam enno rakala resources ni register cheyochu. Kani, most common use case **JDBC DataSource** ni register cheyyadam.

*   **What is a DataSource?** Idi oka object, adi database connections ni manage chestundi.
*   **What is a Connection Pool?** Prathi sari kotha database connection create cheyyadam anedi chala costly (slow) pani. Anduke, DataSource lona oka **Connection Pool** untundi. Idi server start ayinappude konni connections ni ready ga create chesi, oka "pool" lo peduthundi. Mana app ki connection kavali annappudu, ee pool nunchi a ready-made connection theesukuni isthundi. Pani aipogane, aa connection ni malli pool lo pettesthundi. This dramatically improves performance! 🚀

### Let's Configure It! - A 4-Step Guide 📝

Database connection ni JNDI tho configure cheyyadam ante, ee 4 steps follow avvali.

#### Step 1: Add the JDBC Driver 🚚

First, mee database ki సంబంధించిన JDBC driver JAR file ni (e.g., `mysql-connector-java.jar`, `postgresql.jar`) download chesi, daanini Tomcat `lib` folder (`$CATALINA_HOME/lib/`) lo pettandi. Ee folder lo unte, adi Tomcat ki and anni webapps ki kanipisthundi.

#### Step 2: Define the Resource in `context.xml` ✍️

Ee step lo manam JNDI phonebook lo mana database details ni register chestham. Ee configuration ni manam webapp loni `META-INF/context.xml` file lo or Tomcat `conf/context.xml` (global ga) file lo pettachu. Best practice is to keep it with your app in `META-INF/context.xml`.

```xml
<!-- In META-INF/context.xml -->
<Context>
  <Resource name="jdbc/myAppDB"
            auth="Container"
            type="javax.sql.DataSource"
            driverClassName="com.mysql.cj.jdbc.Driver"
            url="jdbc:mysql://localhost:3306/my_database?autoReconnect=true"
            username="my_db_user"
            password="my_db_password"
            maxTotal="20"
            maxIdle="10"
            maxWaitMillis="-1"/>
</Context>
```
*   `name="jdbc/myAppDB"`: Idi mana JNDI phonebook lo ee resource peru.
*   `type="javax.sql.DataSource"`: Idi oka DataSource ani chepthunnam.
*   `driverClassName`, `url`, `username`, `password`: Ivvi mee database connection details.
*   `maxTotal`, `maxIdle`, `maxWaitMillis`: Ivvi connection pool settings.

#### Step 3: Link the Resource in `web.xml` 🔗

Ippudu, mana application ki "Hey, nenu `jdbc/myAppDB` ane JNDI resource ni vadalanukuntunna" ani cheppali. Ee linking manam `WEB-INF/web.xml` lo chestham.

```xml
<!-- In WEB-INF/web.xml -->
<resource-ref>
  <description>DB Connection</description>
  <res-ref-name>jdbc/myAppDB</res-ref-name>
  <res-type>javax.sql.DataSource</res-type>
  <res-auth>Container</res-auth>
</resource-ref>
```

#### Step 4: Lookup and Use in Java Code 👨‍💻

Finally, mana Java code lo (e.g., in a Servlet), manam JNDI ni adigi, aa DataSource ni thechukuni, connection ni vadukuntam.

```java
import javax.naming.Context;
import javax.naming.InitialContext;
import javax.sql.DataSource;
import java.sql.Connection;

// ... inside your servlet method ...

Connection conn = null;
try {
  // 1. Get the JNDI Initial Context
  Context initContext = new InitialContext();

  // 2. Lookup the resource from the phonebook
  // The "java:/comp/env/" prefix is mandatory!
  DataSource ds = (DataSource) initContext.lookup("java:/comp/env/jdbc/myAppDB");

  // 3. Get a connection from the pool
  conn = ds.getConnection();

  // 4. Use the connection to do your database work...
  // ...

} catch (Exception e) {
  e.printStackTrace();
} finally {
  // 5. Always close the connection to return it to the pool
  if (conn != null) {
    try { conn.close(); } catch (Exception e) {}
  }
}
```
That's it! Ee setup tho, mee application chala professional ga, portable ga, and performant ga untundi. Next, manam Tomcat lo logging ela pani chestundo chuddam.

---
**Previous Topic:** [8. Application Deployment & Management 🚀](./08_Application_Deployment_and_Management.md)
**Next Topic:** [10. Logging in Tomcat 📝](./10_Logging_in_Tomcat.md)
