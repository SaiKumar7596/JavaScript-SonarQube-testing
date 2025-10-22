
# 🧩 SonarQube Self-Contained Lab Setup & JavaScript Project Analysis

## 🎯 Purpose

This documentation guides you through installing **SonarQube** on Ubuntu, setting up the **Sonar Scanner CLI**, and performing static code analysis for a **JavaScript (Angular)** project — all in a **self-contained single-server setup** (no external DB or CI/CD pipeline required).

---

## 1️⃣ Prerequisites

| Component       | Requirement                        |
| --------------- | ---------------------------------- |
| OS              | Ubuntu 22.04 LTS                   |
| RAM             | Minimum 4GB (8GB recommended)      |
| Java            | OpenJDK 17 (for running SonarQube) |
| User Privileges | `sudo` access                      |
| Application     | JavaScript / Angular project       |
| Network         | Port `9000` open for SonarQube     |

---

<img width="1365" height="638" alt="image" src="https://github.com/user-attachments/assets/98a9d440-f062-491d-8d9f-a71faa0cf413" />



<img width="602" height="81" alt="image" src="https://github.com/user-attachments/assets/e980c03f-433f-4fa0-9284-4015c627f8e6" />

<img width="602" height="232" alt="image" src="https://github.com/user-attachments/assets/33f1cd46-1d4e-4dcd-a0dd-6334aba55bf8" />

<img width="602" height="300" alt="image" src="https://github.com/user-attachments/assets/fe9e0d57-51fb-4cca-9f8a-6715aeb2d915" />

<img width="602" height="270" alt="image" src="https://github.com/user-attachments/assets/fd241c58-cdac-4eb9-a5eb-0597789107c3" />



## 2️⃣ Set Hostname

```bash
sudo hostnamectl set-hostname build-sonar-test
sudo init 6
```
<img width="602" height="36" alt="image" src="https://github.com/user-attachments/assets/6d10b582-f9c9-475f-99ff-3efd75826365" />

---

## 3️⃣ Install Required Packages

Update and install dependencies:

```bash
sudo apt update -y
sudo apt install -y openjdk-17-jdk git wget unzip
```

Verify installations:

```bash
java -version
git --version
```
<img width="602" height="136" alt="image" src="https://github.com/user-attachments/assets/761279b2-b14a-4265-a13e-a4fb2c93c9c6" />

---

## 4️⃣ Install and Configure SonarQube

### Step 1 — Create SonarQube user

```bash
sudo useradd -m -d /opt/sonarqube -r -s /bin/bash sonar
```

### Step 2 — Download and extract SonarQube

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip
sudo unzip sonarqube-10.6.0.92116.zip
sudo mv sonarqube-10.6.0.92116 sonarqube
sudo chown -R sonar:sonar sonarqube
```

<img width="602" height="213" alt="image" src="https://github.com/user-attachments/assets/49b4ef6a-e590-4dc3-ae71-6d1029c4c3bd" />

<img width="602" height="48" alt="image" src="https://github.com/user-attachments/assets/fe47c7e2-a537-45f1-a41c-bb404e2d1a0e" />


### Step 3 — Configure SonarQube

```bash
sudo nano /opt/sonarqube/conf/sonar.properties
```

Add the following:

```properties
sonar.web.host=0.0.0.0
sonar.web.port=9000
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## 5️⃣ Start SonarQube

Start the SonarQube service as the `sonar` user:

```bash
sudo -u sonar /opt/sonarqube/bin/linux-x86-64/sonar.sh start
```

Check status:

```bash
sudo -u sonar /opt/sonarqube/bin/linux-x86-64/sonar.sh status
```

<img width="602" height="138" alt="image" src="https://github.com/user-attachments/assets/a2df1dec-fae4-42de-ab18-b9d659b4d55c" />


Verify process:

```bash
ps aux | grep sonar
```

---

## 6️⃣ Access SonarQube Dashboard

Open in your browser:

```
http://<server-ip>:9000
```

Default login credentials:

```
Username: admin
Password: admin
```
<img width="602" height="289" alt="image" src="https://github.com/user-attachments/assets/2e431461-949a-4579-9570-717f9619a7c1" />

You will be prompted to **change the password** on first login.


<img width="602" height="285" alt="image" src="https://github.com/user-attachments/assets/55a15ab2-145b-46e6-9249-2eab6eb6fe06" />

---

## 7️⃣ Generate Authentication Token

1. Log in to the SonarQube dashboard.
2. Go to **My Account → Security → Generate Tokens**.
3. Give a name, e.g., `js-lab-token`.
4. Click **Generate** and **copy the token** securely.

> You’ll use this token in the CLI for authentication instead of your password.

---

## 8️⃣ Install Sonar Scanner (for JavaScript / Angular Analysis)

### Step 1 — Download Sonar Scanner

If the latest version is restricted (403 error), use a working older one:

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-5.0.1.3006-linux.zip
sudo unzip sonar-scanner-5.0.1.3006-linux.zip
sudo mv sonar-scanner-5.0.1.3006-linux sonar-scanner
```

### Step 2 — Set up environment variables

```bash
sudo nano /etc/profile.d/sonar-scanner.sh
```

Add:

```bash
export PATH=$PATH:/opt/sonar-scanner/bin
```

Save and reload:

```bash
source /etc/profile.d/sonar-scanner.sh
```

### Step 3 — Verify installation

```bash
sonar-scanner -v
```

Expected output:

```
INFO: SonarScanner 5.0.1.3006
INFO: Java 17.0.7 Eclipse Adoptium (64-bit)
INFO: Linux 6.x amd64
```

✅ Sonar Scanner is now ready to use!

---

## 9️⃣ Clone JavaScript / Angular Project

```bash
cd ~
git clone <your-angular-repo-url>
cd Angular-Calc-App
```

Example:

```bash
git clone https://github.com/example/Angular-Calc-App.git
cd Angular-Calc-App
```
<img width="602" height="150" alt="image" src="https://github.com/user-attachments/assets/3a049467-71e9-47d8-b16b-58d4a7a434ca" />

---

## 🔟 Configure `sonar-project.properties`

Create the configuration file in your project root:

```bash
sudo nano sonar-project.properties
```

Paste the following content (edit IP & token):

```properties
# Project identification
sonar.projectKey=AngularCalcApp
sonar.projectName=Angular Calculator App
sonar.projectVersion=1.0

# Source settings
sonar.sources=.

# Exclude unnecessary directories
sonar.exclusions=node_modules/**,**/*.spec.ts

# Encoding
sonar.sourceEncoding=UTF-8

# SonarQube server details
sonar.host.url=http://<your-sonarqube-server-ip>:9000
sonar.login=<your-generated-token>
```

Example:

```properties
sonar.host.url=http://13.59.89.88:9000
sonar.login=sqp_abc123xyz456token
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## 1️⃣1️⃣ Run SonarQube Analysis

Run the scanner from your project directory:

```bash
sonar-scanner
```

You’ll see logs like:

```
INFO: Scanner configuration file: /opt/sonar-scanner/conf/sonar-scanner.properties
INFO: Project root configuration file: sonar-project.properties
INFO: Analyzing Angular Calculator App
INFO: EXECUTION SUCCESS
INFO: Analysis report uploaded to http://<server-ip>:9000/dashboard?id=AngularCalcApp
```
<img width="602" height="197" alt="image" src="https://github.com/user-attachments/assets/914ddd00-6fb3-48f1-a568-839f65dcc4bd" />

---

## 1️⃣2️⃣ Verify Results on SonarQube Dashboard

1. Open the browser and visit:

   ```
   http://<server-ip>:9000
   ```

2. Navigate to:

   ```
   Projects → Angular Calculator App
   ```
<img width="602" height="119" alt="image" src="https://github.com/user-attachments/assets/7cc4fa65-09fe-4e91-951b-37cf6c4320d0" />

<img width="602" height="299" alt="image" src="https://github.com/user-attachments/assets/9c7edaff-9a8e-41d1-bdc9-cad575826776" />


3. Review metrics:

   | Metric             | Description                         |
   | ------------------ | ----------------------------------- |
   | 🐞 Bugs            | Coding errors that may cause issues |
   | 🔐 Vulnerabilities | Security flaws                      |
   | ✅ Code Smells      | Maintainability issues              |
   | 📊 Duplications    | Repeated code blocks                |

<img width="602" height="314" alt="image" src="https://github.com/user-attachments/assets/c0e954c1-0a73-4f99-ad30-fe8235f86b65" />

---

## ✅ Lab Status Checklist

| Step                               | Status |
| ---------------------------------- | ------ |
| Java Installed                     | ✅      |
| SonarQube Installed & Configured   | ✅      |
| SonarQube Running on Port 9000     | ✅      |
| Sonar Scanner Installed            | ✅      |
| JavaScript Project Cloned          | ✅      |
| `sonar-project.properties` Created | ✅      |
| Project Analyzed Successfully      | ✅      |
| Results Visible on Dashboard       | ✅      |


