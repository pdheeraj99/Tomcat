# 4. Classloading in Tomcat 🤓

Hello geniuses! 🧠 Welcome to one of the most powerful (and sometimes confusing) topics in Tomcat: **Classloading**. Manam poyina chapter lo `WEB-INF/lib` and `WEB-INF/classes` folders gurinchi matladukunnam. Ippudu, Tomcat aa folders ni ela use chesukuntundo, and asalu enduku antha special o chuddam.

### Class Loader ante enti? Asalu enduku ee godava? 🤔

Java lo, **Class Loader** anedi `.class` files ni disk nunchi theesukuni, JVM memory loki load chese oka special object. Simple ga, manam rasina code ni run cheyyadaniki ready chesedi ide.

Normal Java applications lo class loaders simple ga untayi. Kani Tomcat lanti server ki, oka pedda challenge undi: **multiple web applications ni okate JVM lo, okariki inkokaru disturb avvakunda run cheyyadam**.

Imagine oka apartment lo rendu families unnay. Family A ki `library-v1.jar` kavali, Family B ki `library-v2.jar` kavali. Rendu okate peru, kani different versions. Rendu kalisipothe pedda godava avuthundi kada? 💥 Ee godava ni aapadanike Tomcat thana sontha, super smart class loader system ni create chesukundi.

### Tomcat Class Loader Hierarchy - The Official Tree 🌳

Tomcat start ayinappudu, ee kindha cheppina hierarchy lo class loaders ni create chestundi. Parent meedha, child kindha untundi.

```
      Bootstrap (JRE core classes - java.lang.* etc.)
          |
       System (Tomcat's internal startup classes)
          |
       Common (Shared by Tomcat & all webapps - CATALINA_HOME/lib)
       /     \
  Webapp1   Webapp2 ... (Your apps! - WEB-INF/classes & WEB-INF/lib)
```

1.  **Bootstrap:** Idi anitiki pedda. JRE lo unde core Java classes (`rt.jar`) ni load chestundi.
2.  **System:** Idi `CLASSPATH` variable ni **ignore** chestundi! Tomcat startup scripts (`catalina.sh`/`.bat`), deenini `bootstrap.jar` and `tomcat-juli.jar` (logging kosam) lanti Tomcat internal classes tho build chestayi.
3.  **Common:** Ee class loader `$CATALINA_HOME/lib` lo unna JARs ni load chestundi. Ee classes, Tomcat ki and **anni web applications ki** kanipistayi. Common ga vadalsina libraries (like `servlet-api.jar`) ikkada untayi.
4.  **WebappX:** Idi asalu hero! Prathi web application ki, Tomcat oka separate class loader ni create chestundi. Idi kevalam aa app loni `/WEB-INF/classes` and `/WEB-INF/lib/*.jar` files ni matrame chustundi.

### The Delegation Model - Parent-First... with a Twist! 🌀

Standard Java lo, class loaders **Parent-First** model ni follow avuthayi. Ante, "Nannu oka class adigithe, first nenu ma nanna (parent) ni adugutha. Aayana ivvalekapothe, appudu nenu vethukutha."

Kani, **Webapp Class Loader** ee rule ni break chestundi! Servlet Specification prakaram, adi ee kindha order follow avuthundi:

1.  First, JRE core classes kosam **Bootstrap** loader ni check chestundi (evvaru override cheyyakudadhu kabatti).
2.  Taruvatha, **thanu sonthagaa** `/WEB-INF/classes` lo vethukuthundi.
3.  Appatiki dorakapothe, `/WEB-INF/lib/` lo unna JARs lo vethukuthundi.
4.  Inka dorakapothe matrame, ippudu thana parent (`Common` loader) ni aduguthundi.

This is the secret sauce! 🌶️ Ee chinna change valla, prathi web application first thana sontha libraries ke preference isthundi.

### The Superpower: WebApp Isolation 🦸‍♂️

Ee classloading model valla manaki rendu pedda superpowers vasthayi:

1.  **No Library Conflicts:** Ippudu, Webapp A `library-v1.jar` and Webapp B `library-v2.jar` ni okate Tomcat lo, em conflict lekunda vadachu. Endukante, prathi app thana sontha `WEB-INF/lib` lo matrame chustundi. Problem solved! ✨
2.  **Easy Reloading:** Manam oka webapp ni update cheyyali anukunte, server mothanni restart cheyyalsina avasaram ledu. Tomcat just aa particular webapp ki unna `WebappX` class loader ni destroy chesi, kothadi create chestundi. Antha smooth ga aipothundi!

**Important Note:** Ee isolation valla, `Common` class loader lo unna class, `Webapp` class loader lo unna class ni **chudalekapovachu**. Ee vishayam advanced debugging lo gurthu pettukovali.

Ee concept konchem complex anipinchina, aartham chesukunte Tomcat ni inka baaga control cheyochu. Next, manam request asalu lopaliki ela vastundo, aa pipeline gurinchi chuddam.

---
**Previous Topic:** [3. WebApp Structure 🏗️](./03_WebApp_Structure.md)
**Next Topic:** [5. Connectors and Request Pipeline 🚚](./05_Connectors_and_Request_Pipeline.md)
