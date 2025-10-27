# 1. Tomcat 10.1 Guide: Intro & Setup 🚀

Namaste friends! 🙏 Manam eeroju nunchi official Tomcat 10.1 documentation ఆధారంగా, anni concepts ni clear-cut ga, simple Teluglish lo nerchukundam. Ee kotha series inka detailed ga and accurate ga untundi. So, let's start from scratch and become Tomcat experts! 💪

### Tomcat 10.1 ante enti? Asalu katha enti? 🤔

Simple ga cheppalante, **Apache Tomcat 10.1** anedi mana Java web applications run avvadaniki oka powerful engine laantidi. Idi oka **Servlet Container** or **Web Container**.

Official ga cheppalante, idi ee Jakarta EE specifications ni implement chestundi:
*   **Jakarta Servlet 6.0**
*   **Jakarta Pages (JSP) 3.1**
*   **Jakarta Expression Language (EL) 5.0**
*   **Jakarta WebSocket 2.1**
*   ... and more!

Ante, ee rules anni follow ayye web applications ni manam Tomcat lo easy ga run cheyochu anamata.

### Setup Cheddama? - Just 4 Simple Steps! 🛠️

Tomcat ni set up cheyadam anedi chala easy, oka coffee thaginantha! ☕

#### Munduga kavalsindi (Prerequisite):

*   Mee computer lo **Java Development Kit (JDK)** install ayyi undali. Tomcat 10.1 ki **Java 11 or a newer version** kavali.

#### Step 1: Download the Engine! 📥

1.  First, Apache Tomcat official website ki vellandi: [Tomcat 10 Downloads Page](https://tomcat.apache.org/download-10.cgi)
2.  "Core" section lo, mee Operating System batti `zip` (Windows kosam) or `tar.gz` (Mac/Linux kosam) file ni download cheskondi.

#### Step 2: Unzip the Package! 📦

Download chesina file ni oka folder loki extract (unzip) cheyandi. For example, `C:\apps\tomcat-10.1` or `/home/user/tomcat-10.1`. Ee folder ni manam `CATALINA_HOME` antamu.

#### Step 3: Start the Engine! ▶️

1.  Command Prompt or Terminal open cheyandi.
2.  Tomcat `bin` directory loki vellandi.
    *   **Windows:** `cd C:\apps\tomcat-10.1\bin`
    *   **Mac/Linux:** `cd /home/user/tomcat-10.1/bin`
3.  Ippudu magic cheddam!
    *   **Windows lo:** `startup.bat` ani type chesi Enter kottandi.
    *   **Mac/Linux lo:** `./startup.sh` ani type chesi Enter kottandi.

Oka kotha window open ayyi, server start ayyina logs kanipistayi. "Server startup in [xxx] ms" ani vaste, manam success ayinatte! 🎉

#### Step 4: Verify Cheyandi! ✅

Mee favorite web browser open chesi, ee address ni type cheyandi:
`http://localhost:8080`

Apache Tomcat home page kanipisthe, **Congratulations!** Meeru successfully Tomcat ni install chesi, run chesaru! 🥳

### Tomcat Folders - Oka Quick Tour! 🗺️

Tomcat folder lo konni important sub-folders untayi. Vaati gurinchi telusukundam:
*   `/bin`: Tomcat ni start (`startup.sh` / `startup.bat`) and stop (`shutdown.sh` / `shutdown.bat`) cheyyadaniki scripts ikkade untayi.
*   `/conf`: Configuration files anni ikkade untayi. Most important file: `server.xml`. Deeni gurinchi manam taruvatha chuddam.
*   `/webapps`: Mana web applications (`.WAR` files) anni ikkade petti deploy chestham.
*   `/logs`: Tomcat logs anni ee folder lone save avuthayi. Emaina problem vasthe, manam chudalsina first place ide.
*   `/lib`: Tomcat and anni web applications ki common ga kavalsina JAR files ikkada untayi.

That's it for the introduction! Chala simple kada? Next chapter lo manam Tomcat asalu lona ela pani chestundo, daani architecture gurinchi deep ga matladukundam.

---
**Next Topic:** [2. Tomcat Architecture Deep Dive 🏛️](./02_Tomcat_Architecture_Deep_Dive.md)
