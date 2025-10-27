# 8. Application Deployment & Management 🚀

Hello managers! 👨‍💼 Manam ippati varaku web application ni `webapps` folder lo petti deploy cheyyadam chusam. Kani, production server lo, server run avuthunappudu kotha application ni deploy cheyyali, or unna daanini aapi, start cheyyali. Ee panulu cheyyadaniki Tomcat manaki konni powerful tools isthundi. Let's learn how to manage our apps like a pro!

### App Management Enduku Important? 🤔

Imagine, server run avuthundi, users app ni use chestunnaru. Manam oka kotha version release cheyyali. Server ni shutdown chesi, app ni update chesi, malli start cheyyadam anedi chala downtime ki kaaranam avuthundi. Anduke, Tomcat run avuthunappudu apps ni manage cheyyadaniki manaki ee tools kavali.

Tomcat provides three main tools for this:
1.  **The Manager App** (Web Interface)
2.  **The Host Manager App** (Web Interface for Virtual Hosts)
3.  **The Deployer** (Command-line tool)

**Security Note:** Ee tools chala powerful. So, by default, security reasons valla evaru access cheyyaleru. Manam first `conf/tomcat-users.xml` file lo ee tools ni access cheyyadaniki oka user ni create cheyyali.

### Step 0: User ni Create Cheddam! 🧑‍🔧

`conf/tomcat-users.xml` file open chesi, `<tomcat-users>` tag lona ee kindha cheppina users ni add cheyandi:

```xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<role rolename="admin-gui"/>

<user username="manager" password="secretpassword" roles="manager-gui,manager-script" />
<user username="admin" password="anothersecret" roles="admin-gui" />
```
*   **`manager-gui`:** Manager App web interface ni access cheyyadaniki.
*   **`manager-script`:** Manager App ni scripts (like Ant, curl) tho access cheyyadaniki.
*   **`admin-gui`:** Host Manager App web interface ni access cheyyadaniki.

**Important:** `password` ni meeku nachina strong password tho replace cheyyandi! Ee changes taruvatha, Tomcat ni restart cheyyali.

---

### 1. The Manager App - The Control Panel 🕹️

Idi oka web application, daani dwara manam server lo unna migatha web applications ni control cheyochu.

*   **How to Access:** `http://localhost:8080/manager/html`
*   **Login:** Ippude manam create chesina `manager`/`secretpassword` tho login avvandi.

**Manager App tho em cheyochu?**
*   **List Applications:** Server lo run avuthunna apps anni, vaati status (running/stopped) tho saha chudochu.
*   **Start, Stop, Reload, Undeploy:** Oka running app ni aapa-vaccu (`Stop`), aagina app ni start chey-vaccu (`Start`), app ni reload chey-vaccu (`Reload`), or server nunchi completely theesey-vaccu (`Undeploy`).
*   **Deploy New Apps:** Mee computer lo unna `.WAR` file ni direct ga ee web page nunchi upload chesi deploy cheyochu.
*   **Check for Memory Leaks:** Oka app ni reload or undeploy chesinappudu, adi theesukunna memory antha release chesinda leda ani chudochu. Idi chala important feature!

---

### 2. The Host Manager App - The Virtual Host Guru 🧘

Manager App, applications ni manage chesthe, Host Manager App **virtual hosts** ni manage chestundi.

*   **How to Access:** `http://localhost:8080/host-manager/html`
*   **Login:** `admin`/`anothersecret` tho login avvandi.

**Host Manager App tho em cheyochu?**
*   **List Virtual Hosts:** Server lo configure ayi unna virtual hosts (`<Host>` elements) anni chudochu.
*   **Add/Remove Hosts:** Server run avuthunappudu, manam dynamic ga kotha virtual host (`www.newcompany.com`) ni add cheyochu or unna daanini theeseyochu.

**Note:** Ee tool konchem advanced. Manam virtual hosts tho pani chestunappudu matrame deenini vadatham.

---

### 3. The Deployer - The Automation Expert 🤖

Idi command-line tool. Manager App chese panulu anni, manam command prompt nunchi cheyochu.

*   **Why use this?** Automation! Manam CI/CD pipeline lo (e.g., Jenkins, GitLab CI) application ni automatically deploy cheyyali anukunte, ee command-line tool chala useful.
*   **How it works?** The Deployer is a JAR file that uses the Manager App's scriptable interface. It sends commands to the Manager App using HTTP requests.

**Example Command:**
```bash
# Deploy a new application
java -jar $CATALINA_HOME/lib/catalina-ant.jar \
     -Dcatalina.home=$CATALINA_HOME \
     -Dmanager.url=http://localhost:8080/manager/text \
     -Dmanager.username=manager \
     -Dmanager.password=secretpassword \
     -Dcontext.path=/my-new-app \
     -Dwar=file:/path/to/my-new-app.war \
     deploy
```
Ee tools tho, Tomcat lo app management anedi chala easy and flexible aipothundi. Next, manam JNDI and database connections gurinchi matladukundam!

---
**Previous Topic:** [7. Tomcat Configuration: server.xml 🛠️](./07_Tomcat_Configuration_server_xml.md)
**Next Topic:** [9. JNDI and JDBC DataSources 🗄️](./09_JNDI_and_JDBC_DataSources.md)
