### 1. **Which protocols appear in the trace (Wireshark “Protocol” column)?**

From the screenshot, only these appear:

* **TCP**
* **HTTP**

✅ No **QUIC, DNS, UDP, TLSv1.2** appear in the trace.

---

### 2. **How long did it take from HTTP GET to HTTP OK?**

* Frame **114**: HTTP **GET** request (at `2.418881444` seconds).
* Frame **116**: HTTP **304 Not Modified** response (at `2.443270544` seconds).

**Time difference** = `2.443270544 - 2.418881444 = 0.0243891 seconds` ≈ **24 ms**.

---

### 3. **What is the Internet address of gaia.cs.umass.edu and of your computer?**

* Destination (server) = **128.119.245.12** → gaia.cs.umass.edu
* Source (client) = **192.168.1.65** (your local computer)

---

### 4. **What browser issued the HTTP request?**

Look at the `User-Agent:` header inside the HTTP request:

```
Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 
(KHTML, like Gecko) Chrome/139.0.0.0 Safari/537.36
```

This means the request came from **Google Chrome**.

➡️ Correct answer: **Other (Chrome)**

---

### 5. **What is the destination port number for the HTTP request?**

In the TCP section of Frame 114:

```
Destination Port: 80
```

➡️ The destination port is **80** (standard HTTP).

---

### 6. **Print the two HTTP messages (GET and OK)**

From your trace:

* **Frame 114 – HTTP GET request**:

  ```
  GET /wireshark-labs/INTRO-wireshark-file1.html HTTP/1.1
  Host: gaia.cs.umass.edu
  Connection: keep-alive
  Cache-Control: max-age=0
  Upgrade-Insecure-Requests: 1
  User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 
              (KHTML, like Gecko) Chrome/139.0.0.0 Safari/537.36
  Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,
          image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
  Accept-Encoding: gzip, deflate
  Accept-Language: en-US,en;q=0.9
  If-None-Match: "51-63da2f39dfe78"
  If-Modified-Since: Sun, 31 Aug 2025 05:59:01 GMT
  ```

* **Frame 116 – HTTP Response (304 Not Modified)**:

  ```
  HTTP/1.1 304 Not Modified
  Date: Sun, 31 Aug 2025 05:59:01 GMT
  Server: Apache/2.4.29 (Ubuntu)
  ETag: "51-63da2f39dfe78"
  Content-Type: text/html
  Connection: keep-alive
  ```

(If you actually select `File > Print > Selected Packet Only > Print as Displayed`, you’d get exactly this output formatted.)
