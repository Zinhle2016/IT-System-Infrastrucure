# System Administration & IT Infrastructure Services: Course 4
## Practical Task: Basic Server Setup (Apache via XAMPP)

This repository documents the setup of a local web server, resolving port conflicts, and configuring a basic directory structure.

---

###  Services Configured
* **Apache HTTP Server**: A high-performance, open-source web server used to process and serve web content via HTTP.
* **Service Management**: Utilized the Windows Command Prompt (Administrator) to resolve port conflicts by stopping the IIS service (`iisreset /stop`).
* **Document Root Configuration**: Configured the server to serve content from the `C:\xampp\htdocs\` directory.
* **Networking**: Configured the server to listen on **Port 80**, the standard port for web traffic.

---

### Setup & Verification

#### 1. Server Status (XAMPP Control Panel)
<img width="671" height="422" alt="screenshot1" src="https://github.com/user-attachments/assets/3e86b25c-5198-4d8e-83c7-1218fdbd1296" />

*The Apache service is running successfully (indicated by the green status) and is active on Port 80.*

#### 2. Localhost Verification (Browser)
<img width="897" height="166" alt="screenshot0 2" src="https://github.com/user-attachments/assets/cdf654a0-1fe8-4ad9-aea1-0e8e7d87ed6e" />

*Confirmation that the server is "Live" by accessing `http://localhost/` in the browser, showing the rendered `index.html` file.*

#### 3. Folder Structure (Directory Management)
<img width="1092" height="645" alt="screenshot2" src="https://github.com/user-attachments/assets/1957c617-7174-4713-a947-e4538b9a637e" />

*The physical path of the server's Document Root: `C:\xampp\htdocs\`. This contains the `index.html` entry point for the website.*

---

###Directory Hierarchy
```text
C:\xampp\
└── apache\           <-- Server Binaries & Configs
└── htdocs\           <-- Public Web Directory (Document Root)
    └── index.html    <-- Main Landing Page
Troubleshooting Note
During setup, a Port 80 conflict occurred because Windows IIS was active. I resolved this by running the following command in an elevated Command Prompt:
iisreset /stop
This freed the port for Apache, allowing the service to start successfully.

Conclusion
This practical task successfully validated core IT infrastructure concepts:
* **Service Orchestration**: Successfully starting and stopping system-level services to avoid resource contention.
* **Web Architecture**: Understanding the relationship between the physical file system (htdocs) and the virtualized web address (localhost).
* **Admin Privileges**: Utilizing elevated permissions to modify system states and resolve infrastructure blockers.

