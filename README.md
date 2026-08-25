# Vulnerability Assessment Using Nikto
**Module:** WEB404: Secure Coding Practices  
**Programme:** BE in Software Engineering  
**Assignment:** 1   
**Name:** Tshewang Dorji  
**Date:** 25 August 2026

---

## 1. Introduction

Web applications are commonly exposed to security vulnerabilities that can be exploited by attackers. Vulnerability assessment tools help security professionals identify weaknesses in web servers and applications before they can be misused.

In this practical assignment, **Nikto** is used to perform a vulnerability assessment against a sample web application. Nikto is an open-source web server scanner that checks web servers for potentially dangerous files, outdated software, insecure configurations, and other known security issues.

The purpose of this assessment is to:

- Install and configure Nikto.
- Set up a legal and controlled sample website for testing.
- Perform a vulnerability scan using Nikto.
- Analyse and interpret the scan results.
- Identify possible security risks.
- Recommend appropriate security improvements.

The assessment is performed only against a locally controlled test environment.

---

# 2. Objectives

The main objectives of this practical are:

1. To understand the purpose and functionality of Nikto.
2. To configure a controlled sample web server.
3. To perform a vulnerability scan using Nikto.
4. To identify security weaknesses from the scan results.
5. To interpret the findings produced by Nikto.
6. To recommend appropriate security controls to reduce the identified risks.

---

# 3. Tools and Technologies

The following tools are used for this practical:

| Tool | Purpose |
| --- | --- |
| Nikto | Web server vulnerability scanner |
| Docker | Used to run the sample vulnerable web application |
| OWASP Juice Shop | Controlled vulnerable web application |
| Kali Linux / Linux environment | Used to run Nikto |
| Web Browser | Used to verify that the sample website is accessible |


---

# 4. Lab Environment

The assessment uses the following environment:

**Attacker/Scanner Machine**

- Operating System: Kali Linux
- Tool: Nikto

**Target Machine**

- Application: OWASP Juice Shop
- Location: Local machine
- Example address: `http://localhost:3000`

The basic architecture is:

```
+-------------------+
|    Kali Linux     |
|                   |
|      Nikto        |
+---------+---------+
          |
          | HTTP Request
          |
          v
+-------------------+
| OWASP Juice Shop  |
|                   |
| localhost:3000    |
+-------------------+
```

The target is intentionally vulnerable and is used only for educational testing.

---

# 5. Installation and Setup

## 5.1 Start Docker

Open PowerShell and verified Docker exits or not:

```powershell
docker --version
```

Then verify that Docker is running:

```powershell
docker ps
```

### Evidence 1 — Docker Verification

![alt text](Evidence/image.png)

**Description:**

The image shows that Docker is installed and running successfully on the system.

---

# 6. Running the Sample Web Application

For this assessment, OWASP Juice Shop can be used as the controlled target application.

Run:

```powershell
docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
```

Check that the container is running:

```powershell
docker ps
```

Should see a container with port mapping similar to:

```
0.0.0.0:3000->3000/tcp
```

Open a web browser and visit:

```
http://localhost:3000
```

If the Juice Shop page appears, the target application is running successfully.

### Evidence 2 — Vulnerable Web Application

![alt text](Evidence/image-1.png)

![alt text](Evidence/image-2.png)

![alt text](Evidence/image-3.png)

**Description:**

The image shows that the intentionally vulnerable OWASP Juice Shop application is running successfully on the local machine and can be accessed through the browser.

---

# 7. Installing Nikto

Opened the Kali Linux terminal and Nikto is installed:

```bash
sudo apt update
```

Then install Nikto:

```bash
sudo apt install nikto -y
```

Verify the installation again:

```bash
nikto -Version
```

### Evidence 3 — Nikto Installation

![alt text](Evidence/image-4.png)

**Description:**

The image shows that Nikto has been successfully installed and is ready to perform the vulnerability assessment.

---

# 8. Performing the Nikto Scan

Before starting the scan, verified the target application is running.

From Kali Linux, run:

```bash
nikto -h http://<TARGET-IP>:3000
```

If Kali and the target application are running on the same accessible machine so used the appropriate IP address.

![alt text](Evidence/image-5.png)

```bash
nikto -h http://10.2.23.205:3000
```

Nikto will begin sending HTTP requests to the target server and display information about the web server and possible security issues.

---

# 9. Capturing the Nikto Scan Results

Started the scan.

```bash
nikto -h http://10.2.23.205:3000
```


### Evidence 4 — Nikto Scan

![alt text](Evidence/image-7.png)

![alt text](Evidence/image-8.png)

![alt text](Evidence/image-9.png)

**Description:**

The image shows Nikto performing a vulnerability assessment against the controlled sample web application and displaying the security-related findings identified during the scan.

---

# 10. Saving the Scan Results

It is useful to save the Nikto results to a file.

Run:

```bash
nikto -h http://10.2.23.205:3000 -o nikto-results.txt
```

This saves the results into:

```
nikto-results.txt
```

view the file using:

```bash
cat nikto-results.txt
```

### Evidence 5 — Saved Scan Results

![alt text](Evidence/image-10.png)

![alt text](Evidence/image-11.png)

![alt text](Evidence/image-12.png)

**Description:**

The image shows that the vulnerability assessment results have been successfully saved to a text file for further analysis and documentation.

# 11. Understanding Nikto Findings

Nikto results should not be treated as proof that every reported item is an exploitable vulnerability. Nikto is primarily a **web-server reconnaissance and vulnerability assessment tool**, and some findings require manual verification.

In this assessment, the scan of `http://10.2.23.205:3000` identified several security-related observations, including a missing security header, permissive CORS configuration, an exposed `/ftp/` directory referenced by `robots.txt`, a publicly accessible `/public/` path, and numerous potentially interesting backup or certificate filenames.

The results were analysed based on:

- What was detected?
- Why could it represent a security problem?
- How serious could the issue be?
- Whether the finding requires manual verification?
- How the issue could be mitigated?

---

# 12. Findings Analysis

The following table summarises the **actual findings identified in the Nikto scan**.

| No. | Nikto Finding | Security Risk | Severity | Recommended Mitigation |
| --- | --- | --- | --- | --- |
| 1 | Missing `X-Content-Type-Options` header | Browsers may MIME-sniff content instead of following the declared content type, potentially increasing exposure to content-based attacks. | Low | Configure `X-Content-Type-Options: nosniff`. |
| 2 | `Access-Control-Allow-Origin: *` | Allows cross-origin requests from any origin. This may become a security concern if sensitive resources are accessible through the application. | Medium* | Restrict allowed origins where cross-origin access is not intended. |
| 3 | `/robots.txt` reveals `/ftp/` | Reveals the existence of an interesting directory and may provide attackers with useful reconnaissance information. | Low–Medium | Avoid listing sensitive directories in `robots.txt` and restrict access to sensitive resources. |
| 4 | `/ftp/` detected as interesting | If files are publicly accessible, sensitive or unintended information could potentially be exposed. | Medium* | Restrict directory access and remove unnecessary files. |
| 5 | `/public/` detected as interesting | Publicly accessible resources may expose files or information that should not be available. | Low–Medium* | Review the directory contents and restrict sensitive resources. |
| 6 | Numerous potentially interesting backup/certificate files | If any of these files actually exist and contain sensitive information, source code, backups, certificates, or credentials could potentially be exposed. | Medium–High* | Remove unnecessary files and prevent public access to backup/configuration/certificate files. |
| 7 | WordPress NextGEN Gallery LFI paths detected | Nikto identified known potentially vulnerable paths, but this does not prove that the target is running the vulnerable software or that the vulnerability exists. | Unconfirmed | Manually verify whether the application contains the affected component and update/remove vulnerable software if confirmed. |
| 8 | `x-recruiting` header reveals `/#/jobs` | Provides additional information about an application route and may assist reconnaissance. | Informational–Low | Remove unnecessary custom headers or information that is not required. |

- **Requires manual verification.** The severity depends on what is actually accessible and whether sensitive information is involved.

---

# 13. Interpretation of Findings

## Finding 1 — Missing `X-Content-Type-Options` Security Header

Nikto reported:

```
GET assets/public/favicon_js.ico: The X-Content-Type-Options header is not set.
```

The `X-Content-Type-Options` header provides protection against MIME-type sniffing by browsers. In this case, Nikto detected that the header was not configured for the identified resource.

### Risk

The absence of this header may allow a browser to interpret content differently from its declared MIME type. This can increase the application's exposure to certain browser-based attacks.

### Severity

**Low**

This finding does not by itself demonstrate a successful attack, but it represents a security-hardening weakness.

### Recommendation

Configure the application or web server to return:

```
X-Content-Type-Options: nosniff
```

The configuration should be applied consistently to relevant resources.

---

## Finding 2 — Permissive CORS Configuration

Nikto reported:

```
GET /: Retrieved access-control-allow-origin header: *.
```

This means that the application returns:

```
Access-Control-Allow-Origin: *
```

The wildcard allows resources to be requested by web pages from any origin, subject to the browser's CORS rules.

### Risk

Permissive CORS configuration can become a security problem when sensitive information or functionality is exposed through cross-origin requests.

However, `Access-Control-Allow-Origin: *` is **not automatically a vulnerability**. It can be appropriate for genuinely public resources.

### Severity

**Medium — requires manual verification**

### Recommendation

The application should allow only trusted origins when cross-origin access is required. If the resource is intended to be completely public, the wildcard may be acceptable.

---

## Finding 3 — `/robots.txt` Reveals `/ftp/`

Nikto reported:

```
GET /robots.txt: Entry '/ftp/' is returned a non-forbidden or redirect HTTP code (200).
```

The `robots.txt` file contained an entry pointing to:

```
/ftp/
```

The `robots.txt` file is normally used to provide instructions to search-engine crawlers. It does **not** provide access control.

### Risk

Revealing a directory through `robots.txt` can provide useful reconnaissance information to an attacker. If the directory contains sensitive files, the risk becomes greater.

### Severity

**Low–Medium**

### Recommendation

Sensitive directories should not rely on `robots.txt` for protection. Proper authentication and access-control mechanisms should be used.

---

## Finding 4 — `/ftp/` Directory Detected

Nikto also reported:

```
GET /ftp/: This might be interesting.
```

This indicates that the `/ftp/` path is accessible or responds in a way that Nikto considers interesting.

The finding should be manually verified using:

```bash
curl -i http://10.2.23.205:3000/ftp/
```

![alt text](Evidence/image-13.png)

### Risk

If the directory contains publicly accessible files, an attacker may be able to obtain information that was not intended for public access.

For example, sensitive documents, uploaded files, backups, or configuration information could potentially be exposed.

### Severity

**Medium — requires manual verification**

### Recommendation

The contents of the directory should be reviewed. Unnecessary files should be removed, and sensitive resources should require appropriate access controls.

---

## Finding 5 — `/public/` Directory Detected

Nikto reported:

```
GET /public/: This might be interesting.
```

This indicates that the `/public/` path may contain publicly accessible resources.

### Risk

A public directory is not necessarily a vulnerability. However, if it contains configuration files, source code, credentials, backups, or other sensitive information, it could lead to information disclosure.

### Severity

**Low–Medium — requires manual verification**

### Recommendation

Review the contents of the directory and ensure that only intended public resources are available.

---

## Finding 6 — Potentially Interesting Backup and Certificate Files

A large number of potential backup and certificate filenames were reported by Nikto, including examples such as:

```
/database.jks
/site.tar
/backup.tar
/database.pem
/archive.war
/site.tgz
/backup.jks
/database.tar
```

Nikto described these as:

```
Potentially interesting backup/cert file found.
```

### Important Interpretation

These messages **do not prove that the files exist**.

Nikto is identifying paths that are worth checking. Each file should therefore be manually verified.

For example:

```bash
curl -I http://10.2.23.205:3000/database.jks
```

![alt text](Evidence/image-14.png)

If the response is:

```
404 Not Found
```

the file was not found.

If a sensitive file returns:

```
200 OK
```

then it requires further investigation.

### Risk

If backup, certificate, database, or archive files are publicly accessible, they could potentially expose:

- Source code
- Database information
- Application backups
- Private certificates
- Configuration information
- Credentials or secrets

### Severity

**Medium–High — depending on verification**

### Recommendation

Backup and configuration files should not be stored in publicly accessible web directories. Unnecessary files should be removed and sensitive files should be protected using appropriate access controls.

---

## Finding 7 — Potential NextGEN Gallery LFI

Nikto reported:

```
POST /wp-content/plugins/nextgen-gallery/.../jqueryFileTree.php:
NextGEN Gallery LFI.
```

It also identified a similar path under:

```
/wordpress/wp-content/plugins/nextgen-gallery/
```

### Risk

Local File Inclusion (LFI) vulnerabilities can potentially allow an attacker to access files on a server through a vulnerable application component.

However, this Nikto result **does not prove that the target is vulnerable**. It only indicates that Nikto identified a known potentially vulnerable path.

### Severity

**Unconfirmed**

### Recommendation

Manually verify whether the target actually uses the affected WordPress/NextGEN Gallery component. If it does, the software should be updated to a secure version or removed if it is unnecessary.

---

## Finding 8 — `x-recruiting` Information Disclosure

Nikto reported:

```
GET /: Uncommon header 'x-recruiting' found, with contents: /#/jobs.
```

The application returns a custom HTTP header called:

```
x-recruiting: /#/jobs
```

### Risk

This is not necessarily a vulnerability. However, it provides additional information about the application's routes and functionality.

This information could assist an attacker during reconnaissance.

### Severity

**Informational–Low**

### Recommendation

Remove unnecessary custom headers if they are not required for application functionality.

---



# 14. Risk Classification

The findings from this assessment can be classified using the following categories:

### High

A confirmed vulnerability that could potentially result in serious compromise, sensitive information exposure, remote code execution, or unauthorised access.

**No high-severity vulnerability was confirmed solely from the provided Nikto output.**

### Medium

A weakness that could increase the likelihood or impact of an attack, particularly if sensitive resources are accessible.

Examples from this scan include the potentially accessible `/ftp/` directory and potentially exposed backup files, **subject to manual verification**.

### Low

A minor security weakness or information disclosure with limited direct impact.

Examples include the missing `X-Content-Type-Options` header and the `x-recruiting` information disclosure.

### Informational

Information discovered by the scanner that is useful for reconnaissance but is not necessarily a vulnerability.

For example, the presence of the custom `x-recruiting` header can be treated as informational if it does not expose sensitive information.

---

# 15. Security Recommendations

Based on the Nikto assessment, the following security recommendations can be made.

### 15.1 Configure Security Headers

The application should configure appropriate HTTP security headers, including:

```
X-Content-Type-Options: nosniff
```

Other security headers such as Content-Security-Policy, Referrer-Policy, and Strict-Transport-Security should also be considered according to the application's requirements.

---

### 15.2 Review CORS Configuration

The application currently returns:

```
Access-Control-Allow-Origin: *
```

The CORS configuration should be reviewed to determine whether unrestricted cross-origin access is actually required.

Where sensitive resources are involved, trusted origins should be explicitly specified.

---

### 15.3 Review `/ftp/` Directory

The `/ftp/` directory should be manually inspected to determine whether it contains sensitive or unnecessary files.

If sensitive files are present, access should be restricted or the files should be removed.

---

### 15.4 Review `/public/` Directory

The contents of `/public/` should be reviewed to ensure that only resources intended for public access are available.

Configuration files, credentials, backups, and other sensitive resources should not be stored in publicly accessible locations.

---

### 15.5 Remove Unnecessary Backup Files

Backup files such as:

```
.tar
.tgz
.war
.jks
.pem
.cer
```

should not be stored in publicly accessible web directories.

Old backups and unused files should be removed from production systems.

---

### 15.6 Keep Software and Dependencies Updated

The application and its dependencies should be regularly updated.

In particular, any WordPress plugins or other third-party components identified during the scan should be checked to ensure that they are supported and running secure versions.

---

### 15.7 Minimise Information Disclosure

Unnecessary server and application information should not be exposed through HTTP headers.

The `x-recruiting` header should be reviewed to determine whether it is required.

---

### 15.8 Restrict Sensitive Resources

Administrative pages, backup files, configuration files, certificates, and other sensitive resources should have appropriate authentication and authorisation controls.

---

### 15.9 Perform Regular Security Testing

Security assessment tools such as Nikto can be used periodically to identify web-server misconfigurations and potentially vulnerable resources.

However, automated results should always be manually verified before being classified as confirmed vulnerabilities.

---

### 15.10 Manually Verify Findings

The most important recommendation from this assessment is to manually verify the Nikto findings.

For example:

```bash
curl -i http://10.2.23.205:3000/robots.txt
```

```bash
curl -i http://10.2.23.205:3000/ftp/
```

```bash
curl -I http://10.2.23.205:3000/
```
and for potentially interesting files:

```bash
curl -I http://10.2.23.205:3000/database.jks
```

---

## Overall Assessment

The Nikto scan successfully identified several security-related observations on the target web application. The most notable findings were the **missing `X-Content-Type-Options` header, permissive CORS configuration, the `/ftp/` directory, the `/public/` path, and numerous potentially interesting backup/certificate filenames**.

The large number of backup-file results should **not** be reported as hundreds of vulnerabilities. They are automated checks that require manual verification. Similarly, the reported NextGEN Gallery LFI paths should be considered **unconfirmed** unless the vulnerable component is actually present and the vulnerability can be demonstrated.

Therefore, the assessment demonstrates that Nikto is useful for identifying potential weaknesses and areas requiring further investigation, but manual verification is necessary before determining the actual security impact of each finding.

# 17. Limitations of Nikto

Although Nikto is useful for vulnerability assessment, it has several limitations.

1. Nikto can produce false positives.
2. Not every finding represents an exploitable vulnerability.
3. Nikto is primarily focused on web servers and web-server configuration.
4. It does not replace manual penetration testing.
5. Some modern application vulnerabilities require specialised tools.
6. The scan can generate a large amount of information that requires manual analysis.
7. Some applications may block or limit scanner requests.

Therefore, Nikto should be considered one component of a broader security assessment process.

---

# 18. Conclusion

This shows how Nikto can be used to perform a vulnerability assessment of a web application. A controlled sample web application was configured and scanned using Nikto.

The assessment demonstrated how Nikto can identify information about a web server, security headers, potentially interesting files and directories, and other possible security weaknesses.

The scan results were analysed to understand their potential security impact and appropriate mitigation strategies were recommended.

The also demonstrated that automated vulnerability scanning is useful for identifying potential weaknesses but that the results must be manually reviewed and verified. Nikto should therefore be used as part of a broader vulnerability assessment and web application security testing process.

# References

1. Sullo, C., & Lodge, D. (2026). *Nikto: Web server scanner*. GitHub.
   [https://github.com/sullo/nikto](https://github.com/sullo/nikto)

2. Sullo, C., & Lodge, D. (2026). *Basic testing*. Nikto Wiki.
   [https://github.com/sullo/nikto/wiki/Basic-Testing](https://github.com/sullo/nikto/wiki/Basic-Testing)

3. OWASP Foundation. (2026). *HTTP headers cheat sheet*. OWASP Cheat Sheet Series.
   [https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)

4. MITRE. (n.d.). *CWE-530: Exposure of backup file*. Common Weakness Enumeration.
   [https://cwe.mitre.org/data/definitions/530.html](https://cwe.mitre.org/data/definitions/530.html)

5. MDN Web Docs. (n.d.). *Access-Control-Allow-Origin*. Mozilla.
   [https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin)

6. PortSwigger. (n.d.). *Robots.txt file*. Web Security Academy.
   [https://portswigger.net/kb/issues/00600600_robots-txt-file](https://portswigger.net/kb/issues/00600600_robots-txt-file)

