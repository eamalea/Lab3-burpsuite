# Mobile Security Lab – Intercepting HTTP/HTTPS Traffic with Burp Suite on Android

This lab guides you through configuring an Android emulator to route its traffic through Burp Suite, intercepting and analyzing HTTP/HTTPS requests. You will learn to identify request components (URL, method, headers, cookies, parameters) and understand the role of a CA certificate for HTTPS interception.

---

##  Objectives

- Configure a manual proxy on an Android emulator.
- Intercept HTTP/HTTPS traffic using Burp Suite Community.
- Analyze request details: method, URL, headers, cookies, POST parameters.
- Explain the difference between HTTP and HTTPS and the use of a lab CA certificate.
- Produce a basic audit trace (evidence + context).

---

##  Prerequisites

- Burp Suite Community Edition installed on the host machine.
- Android emulator (e.g., Pixel 6 API 30+) running in Android Studio.
- A test target (e.g., `http://test.aspxnet.vulnweb.com` or any internal lab application).
- Isolated lab network (no real personal data).

> **Security Rules**  
> - Only intercept traffic for authorized targets.  
> - Do not use real credentials or sensitive data.  
> - Remove the CA certificate after the lab.

---

##  Step 1 – Burp Suite Configuration

1. Launch Burp Suite and create a **Temporary Project**.
2. Go to **Proxy → Options** (or **Proxy settings**).

   ![Burp proxy listener settings](lab3-1.png)  
   *Figure 1: Proxy listener configuration (default on 127.0.0.1:8080).*

3. By default, the listener binds to `127.0.0.1:8080`, which is not reachable from the emulator.  
   Click **Add**, bind to **All interfaces** on port `8080`, and save.  

   > **Note**: In a lab environment, binding to all interfaces is acceptable.

4. Ensure **Intercept** is **off** initially (uncheck “Intercept is on”).

---

## Step 2 – Configure Proxy on Android Emulator

1. Start your Android emulator.
2. Go to **Settings → Network & Internet → Internet**.
3. Long-press on the active Wi‑Fi network (e.g., `AndroidWifi`) → **Modify network** → **Advanced options**.
4. Set **Proxy** to **Manual**.

   ![Android manual proxy configuration](lab3-6.png)  
   *Figure 2: Setting manual proxy with host IP and port.*

5. Enter:
   - **Proxy hostname**: IP address of your host machine (e.g., `192.168.100.246`)
   - **Proxy port**: `8080`
6. Tap **Save**.

7. Verify: Open the browser and visit `http://neverssl.com`.  
   In Burp, go to **Proxy → HTTP history**. You should see the request.

   ![Burp HTTP history](lab3-2.png)  
   *Figure 3: HTTP history showing captured requests.*

---

## Step 3 – Intercept HTTPS Traffic (Install Burp CA Certificate)

To decrypt HTTPS, the emulator must trust Burp’s CA certificate.

1. **Export the Burp CA certificate**  
   - In Burp, go to **Proxy → Options** → **Import / export CA certificate** → **Export** → **Certificate in DER format** → save as `burp.der`.

2. **Convert to PEM** (if needed)  
   ```bash
   openssl x509 -inform DER -in burp.der -out burp.crt<img width="1373" height="856" alt="lab3-1" src="https://github.com/user-attachments/assets/7cc152df-cba1-4231-89e9-44c1d1f126c3" />
Install the certificate on the emulator

Drag and drop burp.crt into the running emulator.

Go to Settings → Security → Encryption & credentials → Install a certificate → CA certificate.

 ![Burp HTTP history](lab3-5.png) 
Figure 4: Choosing to install a CA certificate.

Select the burp.crt file, name it (e.g., Burp CA), and confirm.

Test HTTPS interception

Open the browser and visit https://test.aspxnet.vulnweb.com.

Burp should now show decrypted requests/responses.

## Step 4 – Intercept and Analyze a Request
Turn on interception in Burp: Proxy → Intercept → Intercept is on.

Submit a form on the target website (e.g., login page).
Use dummy credentials (e.g., admin / admin).
The request will be paused in Burp.

 ![Burp HTTP history](lab3-3.png) 
*Figure 5: Raw intercepted HTTP request (notice multiple Sec-Fetch-User headers – an anomaly illustration).*

Use the Inspector to examine details:

Request headers (User-Agent, Referer, Cookie, etc.)

Request body parameters (username, password, viewstate, etc.)

 ![Burp HTTP history](lab3-4.png) 
Figure 6: Inspector view displaying POST parameters (tbUsername, tbPassword, _VIEWSTATE, etc.).

Forward the request to see the server response

## Step 5 – Produce a Simple Audit Report
Create a short report containing:

Context: Date, environment (emulator type, host IP, target URL).

Evidence:

Proxy configuration on Android  ![Burp HTTP history](lab3-6.png) 


Burp HTTP history ( ![Burp HTTP history](lab3-2.png) 


Intercepted request  ![Burp HTTP history](lab3-4.png) 


CA certificate installation  ![Burp HTTP history](lab3-5.png) 


Observations:

HTTP method (POST/GET)

Sensitive parameters sent in cleartext (e.g., password)

Missing security headers (HSTS, etc.)

Role of CA certificate for HTTPS interception

✅ Validation Checkpoints
Burp captures at least one request in HTTP history.

The Proxy listener is active and its address:port is documented.

Android proxy is set to Manual with <HOST_IP>:<PORT>.

Intercept was enabled at least for demonstration.

Burp CA certificate is installed and HTTPS traffic is decrypted.

A short report with screenshots and observations is produced.

Cleanup performed (proxy disabled, certificate removed, Burp closed).

🧹 Cleanup
On the emulator:

Settings → Network & Internet → Internet → set Proxy to None.

Settings → Security → remove the Burp CA certificate.

On the host:

Stop Burp Suite.

Delete exported certificate files (burp.der, burp.crt).

Optionally, reset the emulator or revert to a clean snapshot.

