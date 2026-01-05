# How-to-Install-telnet-on-Windows-Server-2012-2016-2019-2025-
How to Install telnet on Windows Server 2012, 2016, 2019, 2025?

This document provides a **step-by-step guide** for installing, verifying, and testing **Telnet Client and Telnet Server** on **Windows Server**.
It is written for **beginners** while maintaining a **professional IT documentation standard**.

---

## 1. Overview of Telnet

**Telnet** is a network protocol used to:

* Test network connectivity
* Verify if a specific **TCP port** is open
* Perform basic remote access (not secure)

⚠️ **Note:**
Telnet transmits data in **plain text** and should only be used for **testing or learning purposes**.

---

## 2. Supported Windows Server Versions

* Windows Server 2012 / 2012 R2
* Windows Server 2016
* Windows Server 2019
* Windows Server 2022

---

## 3. Prerequisites

* Administrator privileges
* Access to Server Manager or command-line tools
* Network connectivity (for testing)

---

## 4. Telnet Components

| Component     | Description                                                       |
| ------------- | ----------------------------------------------------------------- |
| Telnet Client | Used to connect to remote systems (Recommended)                   |
| Telnet Server | Allows remote Telnet connections (Not recommended for production) |

---

## 5. Installation Methods

---

### 5.1 Install Telnet Client Using GUI (Server Manager)

1. Open **Server Manager**
2. Click **Manage** → **Add Roles and Features**
3. Click **Next** until **Features** screen
4. Select **Telnet Client**
5. Click **Install**
6. Wait for completion and click **Close**

---

### 5.2 Install Telnet Client Using Command Prompt (CMD)

1. Open **Command Prompt as Administrator**
2. Run the following command:

```cmd
dism /online /Enable-Feature /FeatureName:TelnetClient
```

**Expected Output:**

```
The operation completed successfully.
```

---

### 5.3 Install Telnet Client Using PowerShell

1. Open **PowerShell as Administrator**
2. Run:

```powershell
Install-WindowsFeature -Name Telnet-Client
```

**Expected Output:**

```
Success : True
Exit Code : Success
Feature Result : {Telnet Client}
```

---

## 6. Verify Telnet Installation

Run the following command in CMD or PowerShell:

```cmd
telnet
```

**Expected Result:**

```
Microsoft Telnet>
```

This confirms that Telnet Client is installed successfully.

---

## 7. Telnet Connectivity Testing

### 7.1 Test Local Server Port

```cmd
telnet localhost 80
```

* Success: Web service is running
* Failure: Service or firewall issue

---

### 7.2 Test Remote Server Port

```cmd
telnet <IP_Address> <Port_Number>
```

**Example:**

```cmd
telnet 192.168.1.110 587
```

---

## 8. Telnet Server Installation (Optional)

⚠️ **Security Warning:**
Telnet Server is insecure and should only be enabled in **test or lab environments**.

---

### 8.1 Install Telnet Server Using CMD

```cmd
dism /online /Enable-Feature /FeatureName:TelnetServer
```

---

### 8.2 Install Telnet Server Using PowerShell

```powershell
Install-WindowsFeature -Name Telnet-Server
```

---

### 8.3 Start Telnet Service

**CMD:**

```cmd
net start telnet
```

**PowerShell:**

```powershell
Start-Service telnet
```

---

## 9. Firewall Configuration (Required for Telnet Server)

```powershell
Enable-NetFirewallRule -DisplayGroup "Telnet Server"
```

---

## 10. Common Troubleshooting

| Issue                      | Cause                  | Solution                  |
| -------------------------- | ---------------------- | ------------------------- |
| `telnet is not recognized` | Client not installed   | Install Telnet Client     |
| Connection failed          | Firewall blocked       | Open port / firewall rule |
| Blank screen               | Port is open           | Normal behavior           |
| Connection closes          | Service not responding | Verify service            |

---

## 11. Security Considerations

* ❌ Telnet is **not encrypted**
* ❌ Do not use for production remote access
* ✅ Use **SSH** for secure communication
* ✅ Disable Telnet Server when not required

---

## 12. Summary

* Telnet Client is useful for **network testing**
* Installation can be done via **GUI, CMD, or PowerShell**
* Telnet Server should only be used in **lab environments**
* Always follow **security best practices**

---

