# 21. Pro Security: Critical Valves & Filters 🛡️

Mawa, security anedi oka chinna vishayam kaadu. Idi oka war. Manam eppudu alert ga undali. Ippudu manam, prathi professional, high-security website lo undalsina konni critical security components ni Tomcat lo ela implement cheyyalo nerchukundam. Ee components ni add cheyyakapothe, mee site security audits lo fail avvachu.

---

### 1. `HttpHeaderSecurityFilter` - The Helmet for Your Website ⛑️

Modern browsers ki chala security features untayi. Kani, vaatini manam server nunchi "on" cheyyamani cheppali. Ee pani cheyyadanike ee filter undi. Idi response lo konni important HTTP headers ni add chestundi.

**How to configure?**
Ee filter ni manam mana webapp `WEB-INF/web.xml` lo configure cheyyali.

```xml
<filter>
    <filter-name>httpHeaderSecurity</filter-name>
    <filter-class>org.apache.catalina.filters.HttpHeaderSecurityFilter</filter-class>
    <init-param>
        <param-name>hstsEnabled</param-name>
        <param-value>true</param-value>
    </init-param>
    <init-param>
        <param-name>antiClickJackingEnabled</param-name>
        <param-value>true</param-value>
    </init-param>
</filter>

<filter-mapping>
    <filter-name>httpHeaderSecurity</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

**What it does?**
*   **HSTS (HTTP Strict Transport Security):** `hstsEnabled="true"` pedithe, ee filter `Strict-Transport-Security` header ni add chestundi. Idi browser ki chepthundi, "Next 1 year varaku, ee domain tho kevalam `https` tho matrame matladu, `http` tho asalu try cheyyaku" ani. This prevents **SSL stripping attacks**.
*   **Anti-Clickjacking:** `antiClickJackingEnabled="true"` pedithe, idi `X-Frame-Options` header ni add chestundi. Idi mee website ni vere evaru `<iframe>` lona load cheyyakunda aaputhundi. This prevents **Clickjacking attacks**, where a hacker loads your site in an invisible frame and tricks the user into clicking something.
*   It also adds other headers like `X-Content-Type-Options` and `X-XSS-Protection` to prevent certain types of **XSS (Cross-Site Scripting) attacks**.

---

### 2. `CsrfPreventionFilter` - The Anti-Impersonation Guard 💂

**CSRF (Cross-Site Request Forgery)** anedi chala common and dangerous attack.
*   **How it works:** Imagine, meeru mee bank website lo login ayyi unnaru. Ippudu, meeru vere tab lo oka hacker site open chesaru. Aa site lona, mee bank ki a "transfer money" request pampinche oka hidden form undochu. Meeru aa site lo edoka button click cheyagane, aa form mee browser dwara, mee session cookie tho paatu, bank ki velthundi. Bank emo, request meere pampincharu anukuni, money transfer chestundi! 😱

**How to prevent this?**
`CsrfPreventionFilter` ee attack ni aaputhundi.
*   **The Technique:** Idi prathi user ki a oka unpredictable, random **token** (a secret code) generate chestundi. Ee token ni hidden field ga prathi form lo and URL lo add chestundi.
*   User form submit chesinappudu, ee filter check chestundi, "Ee request tho vachina token, nenu user ki ichina token okate na?" ani. Okate aithe matrame, request ni allow chestundi. Hacker ki a token theliyadu kabatti, aayana pampina request fail avuthundi.

**How to configure in `web.xml`:**
```xml
<filter>
    <filter-name>csrf</filter-name>
    <filter-class>org.apache.catalina.filters.CsrfPreventionFilter</filter-class>
    <init-param>
        <param-name>entryPoints</param-name>
        <param-value>/login.jsp,/home.jsp</param-value> <!-- Token check cheyyakudani pages -->
    </init-param>
</filter>

<filter-mapping>
    <filter-name>csrf</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```
**Important:** Ee filter ni enable chesaka, mee JSPs lo unna anni forms lo, URLs lo `org.apache.catalina.filters.CSRF_NONCE` ane session attribute ni a hidden field ga or URL parameter ga add cheyyali.

---

### 3. `RemoteIpValve` - The Real IP Detector 🕵️

Chala sarlu, mana Tomcat server direct ga internet ki expose avvadu. Daani mundu oka **Load Balancer** or a **Reverse Proxy** (like Nginx, Apache httpd) untundi.

*   **The Problem:** Ippudu, anni requests aa proxy nunchi vastayi kabatti, Tomcat ki antha traffic aa proxy IP nunchi vachinattu kanipisthundi. `request.getRemoteAddr()` chesthe, eppudu proxy IP matrame vastundi, asalu user IP theliyadu. Idi logging ki and security ki pedda problem.

*   **The Solution:** `RemoteIpValve` ee problem ni solve chestundi. Proxies usually, asalu user IP ni `X-Forwarded-For` lanti oka special HTTP header lo pampistayi. Ee Valve, aa header ni chadhivi, Tomcat `request` object ni modify chesi, asalu user IP ni `getRemoteAddr()` lo kanipinchela chestundi.

**How to configure in `server.xml` (inside `<Host>` or `<Engine>`):**
```xml
<Valve className="org.apache.catalina.valves.RemoteIpValve"
       internalProxies="PROXY_IP_ADDRESS"
       remoteIpHeader="x-forwarded-for"
       protocolHeader="x-forwarded-proto"
       />
```
*   `internalProxies`: Mee load balancer or proxy IP address. Regular expression vadachu.
*   `remoteIpHeader`: Asalu user IP ye header lo undi?
*   `protocolHeader`: User `http` use chesada `https` use chesada ane information ye header lo undi?

Ee professional security components ni add cheyyadam dwara, meeru OWASP Top 10 lanti chala common web vulnerabilities nunchi mee application ni and mee users ni kapadagalaru.

---

### 4. SSL/TLS - The Secret Tunnel for Data 🚇

*   **Asalu idi enti?** Manam website ni `http://` tho access chesthe, manam pampinche data antha (passwords, credit card details) plain text lo velthundi. Evaraina network madhyalo vintu unte, aa data ni easy ga chadhiveyochu. 😱 Ee problem ni solve cheyyadanike **HTTPS** (HTTP Secure) vachindi.

*   **How it works?** HTTPS, **SSL/TLS** ane protocol ni vaduthundi. Idi client (browser) ki server ki madhya data antha encrypt (lock) chesi pampisthundi. Server daggara matrame aa data ni decrypt (unlock) chese key untundi. So, madhyalo evaraina chusina, వాళ్లకి aartham kaani garbage data matrame kanipisthundi.

#### How to Enable HTTPS in Tomcat?

HTTPS enable cheyyadaniki manaki oka main ingredient kavali: **an SSL Certificate inside a Keystore**.

1.  **Keystore ante enti?** Idi oka password-protected file. Daanilona server's **private key** (chala secret 🤫) and **public certificate** (andaritho share chesukovachu) untayi.

2.  **Certificate ekkada nunchi vastundi?**
    *   **Production:** Let's Encrypt, DigiCert lanti trusted **Certificate Authorities (CAs)** nunchi konali or theesukovali.
    *   **Development/Testing:** Manam JDK tho vachina `keytool` ane command-line utility tho mana sontha **self-signed certificate** ni create chesukovachu.

#### Let's Create a Self-Signed Certificate!

Terminal or Command Prompt open chesi, ee command run cheyandi:

```bash
keytool -genkeypair -alias tomcat -keyalg RSA \
        -keystore /path/to/your/keystore.jks \
        -storepass your_keystore_password \
        -keypass your_key_password \
        -validity 365 \
        -keysize 2048
```
Ee command konni questions aduguthundi (mee peru, city, etc.). Ivvi anni fill cheyandi. Finally, `/path/to/your/keystore.jks` ane file create avuthundi.

#### Configure `server.xml`

Ippudu `conf/server.xml` open chesi, `Connector` for port `8443` ni uncomment chesi, modify cheyandi.

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           SSLEnabled="true"
           scheme="https" secure="true"
           keystoreFile="/path/to/your/keystore.jks"
           keystorePass="your_keystore_password"
           clientAuth="false" sslProtocol="TLS" />
```
*   `port="8443"`: HTTPS standard port.
*   `SSLEnabled="true"`: SSL ni enable cheyyi.
*   `keystoreFile` & `keystorePass`: Manam ippude create chesina keystore file path and password.

---
**Previous Topic (Pro Series):** [20. Pro Performance: Advanced I/O & `sendfile` 🚀](./20_Pro_Performance_Advanced_IO_and_sendfile.md)
**Next Topic (Pro Series):** [22. Pro Clustering: DeltaManager vs. BackupManager 🔄](./22_Pro_Clustering_DeltaManager_vs_BackupManager.md)
