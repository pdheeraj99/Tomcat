# 10. Logging in Tomcat 📝

Hello troubleshooters! 🕵️‍♀️ Oka application run avuthunappudu, lona em jaruguthundo telusukovadam anedi chala important. Emaina error vasthe, asalu enduku vachindo, ekkada vachindo kanipettali. Ee process lo manaki help chesedi **Logging**. Tomcat lo logging ela pani chestundo, daanini manam ela control cheyyalo ee chapter lo chuddam.

### Logging ante enti? 🤔

Simple ga, logging ante application thana status messages ni, errors ni, warnings ni oka chota rayadam. Ee "chota" anedi oka file avvochu or console avvochu. Ee messages ni chadhivi manam application health ni monitor cheyochu and problems ni debug cheyochu.

### Tomcat's Logging Engine: JULI 🪵

Tomcat, logging kosam **JULI** ane oka special system ni vaduthundi.
*   **What is JULI?** Idi standard Java lo unde `java.util.logging` (JUL) framework ki oka extension.
*   **JULI Superpower 💪:** Standard JUL tho unna oka pedda problem ni JULI solve chestundi. Adi enti ante, **per-webapp logging**. JULI, Tomcat classloader hierarchy tho integrate ayyi, prathi web application ki thana sontha, separate logging configuration undela chestundi. So, oka app logs inkoka app logs tho kalisipovu!

### The Control Panel: `conf/logging.properties` 🎛️

Tomcat server mothaniki global logging configuration antha `conf/logging.properties` ane file lo untundi. Ee file ni edit chesi, manam logs ekkadiki vellali, em rayali, ela rayalo control cheyochu.

#### Key Concepts in `logging.properties`:

1.  **Handlers:**
    *   **What:** Log messages ni ekkadiki pampalo decide chesedi **Handlers**.
    *   **Examples:**
        *   `java.util.logging.ConsoleHandler`: Logs ni console ki (Tomcat start chesina black window) pampisthundi.
        *   `org.apache.juli.AsyncFileHandler`: Logs ni oka file ki (e.g., `logs/catalina.out`) asynchronus ga rasthundi.

2.  **Loggers:**
    *   **What:** Mana code lo unde specific packages or classes nunchi vachina log messages ni theesukunedi **Loggers**. Loggers hierarchy lo untayi (e.g., `org.apache.catalina` anedi `org.apache.catalina.core` ki parent).
    *   **How it works:** Manam prathi logger ki oka **level** set cheyochu.

3.  **Levels:**
    *   **What:** Log message severity (theevratha) ni cheppedi **Levels**.
    *   **The levels (from highest to lowest):**
        *   `SEVERE` (pedda error)
        *   `WARNING`
        *   `INFO` (normal information)
        *   `CONFIG`
        *   `FINE`, `FINER`, `FINEST` (detailed debugging info)
    *   **The Rule:** Manam oka logger level ni `INFO` ki set chesthe, adi `INFO`, `WARNING`, and `SEVERE` messages ni matrame log chestundi. Kindha unna (`FINE`, etc.) vaatini ignore chestundi.

4.  **Formatters:**
    *   **What:** Log message ela kanipinchalo (date, time, class name, message) anedi decide chesedi **Formatters**.
    *   **Example:** `java.util.logging.SimpleFormatter`.

### Let's See It in Action! 🎬

`conf/logging.properties` file open chesthe, meeku ilanti lines kanipistayi:

```properties
# 1. Define all the handlers we will use
handlers = 1catalina.org.apache.juli.async.AsyncFileHandler, \
           2localhost.org.apache.juli.async.AsyncFileHandler, \
           java.util.logging.ConsoleHandler

# 2. Set the global default log level
.level = INFO

# 3. Configure a specific handler (e.g., the ConsoleHandler)
java.util.logging.ConsoleHandler.level = FINE
java.util.logging.ConsoleHandler.formatter = java.util.logging.SimpleFormatter

# 4. Configure a specific logger (e.g., for the Catalina engine)
#    and assign a handler to it
org.apache.catalina.core.ContainerBase.[Catalina].[localhost].level = INFO
org.apache.catalina.core.ContainerBase.[Catalina].[localhost].handlers = 2localhost.org.apache.juli.async.AsyncFileHandler
```

**Breaking it down:**
*   Line 1 (`handlers = ...`): Ee configuration lo manam 3 handlers vaduthunnam ani chepthundi.
*   Line 2 (`.level = INFO`): Default ga, anni loggers `INFO` level lo untayi.
*   Line 3 & 4: `ConsoleHandler` ki `FINE` level set chesam, and `SimpleFormatter` vadamani cheppam.
*   Line 5 & 6: `Catalina` engine loni `localhost` host ki sambandinchina log messages (`INFO` level and above) ni `2localhost...FileHandler` ki pampamani chepthunnam. Ante, `logs/localhost.yyyy-mm-dd.log` file loki veltayi!

### Per-WebApp Logging 🌐

Meeku mee web application ki separate logging kavali anukunte, meeru `WEB-INF/classes/logging.properties` ane file create chesi, daanilo mee app-specific logging rules pettuk ovachu. JULI ee file ni automatically theesukuni, mee app varaku matrame apply chestundi.

Logging anedi oka pedda topic, kani ee basics tho meeru Tomcat lo 90% logging tasks ni easy ga handle cheyochu. Next, manam inkonni advanced security topics chuddam!

---
**Previous Topic:** [9. JNDI and JDBC DataSources 🗄️](./09_JNDI_and_JDBC_DataSources.md)
**Next Topic (Pro Series):** [21. Pro Security: Critical Valves & Filters 🛡️](./21_Pro_Security_Critical_Valves_and_Filters.md)
