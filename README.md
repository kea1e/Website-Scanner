# 🛡️ Local Network Security Scanner (`LocalNetworkScanner.ipynb`)

This Jupyter Notebook/Python script performs a **comprehensive security assessment** of your local network. It is designed to help you identify active devices, discover open services, and check for common security misconfigurations or vulnerabilities, providing a detailed report to enhance your network security posture.

## ✨ Key Features

  * **Active Device Discovery:** Scans the local network range (defaults to a /24 subnet based on your local IP) to find all active hosts using ICMP (ping).
  * **Targeted Port Scanning:** Scans for a curated list of **security-critical ports** (e.g., SSH, HTTP, RDP, various databases) to identify accessible services.
  * **Service Banner Grabbing:** Attempts to retrieve the service banner to identify software versions.
  * **Basic Vulnerability Assessment:**
      * **HTTP/HTTPS:** Checks for missing crucial security headers (`X-Frame-Options`, `Content-Security-Policy`, etc.).
      * **Unencrypted Services:** Flags services like **Telnet** and **FTP** as high-severity risks due to plaintext communication.
      * **RDP/Databases/SSH:** Provides high-level security recommendations for these critical services.
  * **Security Scoring:** Calculates an individual **Security Score** for each discovered device based on the severity of found issues.
  * **Detailed Reporting:** Generates a structured JSON report and displays a formatted, easy-to-read summary in the console.

## 🛠️ Requirements

The script is written in Python and uses several standard libraries and a few common network/web libraries.

### Prerequisites

1.  **Python 3.x**
2.  **Jupyter Notebook** (or a Python environment to run the `.ipynb` file)

### Python Dependencies

You will need the following Python libraries. You can install them using `pip`:

```bash
pip install requests ipaddress
```

The script also uses standard libraries: `socket`, `json`, `datetime`, `threading`, `subprocess`, `platform`, `re`, `struct`, and `concurrent.futures`.

## 🚀 Usage

### 1\. Run the Scanner

The script is packaged as a class `LocalNetworkScanner` and executes the `scan_network()` method upon running the file.

1.  Open the `LocalNetworkScanner.ipynb` file in Jupyter Notebook.
2.  Run all cells.

Alternatively, you can save the code cell content as a Python file (e.g., `scanner.py`) and run it from your terminal:

```bash
python scanner.py
```

### 2\. Output and Reporting

Upon completion, the script will:

1.  Print a **formatted summary** of the assessment, including:
      * Total devices found.
      * Overall vulnerability count by severity (High, Medium, Low).
      * An average security score for the network.
      * Detailed information for each device (IP, hostname, open ports, and specific vulnerabilities/recommendations).
2.  Save a **detailed JSON report** to your current directory:
      * Filename format: `local_network_scan_YYYYMMDD_HHMMSS.json`

## 🔎 Service Vulnerability Checks

The scanner currently includes checks for the following security issues:

| Service | Port | Severity | Check | Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **Telnet** | 23 | High | Unencrypted service detected. | Disable Telnet and use SSH instead. |
| **FTP** | 21 | High | Unencrypted service detected. | Use SFTP or FTPS instead. |
| **Databases** | 1433, 3306, 5432, etc. | High | Publicly accessible database port. | Ensure proper security, encryption, and network restrictions. |
| **HTTP** | 80, 8080 | Medium/Low | Missing critical security headers. | Implement security headers like `Content-Security-Policy` and `X-Frame-Options`. |
| **SSH** | 22 | Medium | SSH service accessible. | Ensure key-based authentication and strong passwords are used. |
| **RDP** | 3389 | Medium | RDP service accessible. | Ensure strong authentication and consider VPN access only. |

## ⚠️ Important Note on Security

  * **Self-Assessment Only:** This script is designed for **self-assessment** on **your own local network**. Do **NOT** use it to scan networks you do not own or have explicit permission to audit. Unauthorized scanning is illegal and unethical.
  * **Depth of Scan:** This is a **basic-to-intermediate-level** scanner. It does not replace professional-grade security tools (like Nessus, OpenVAS, or full Nmap scripts) which perform deeper vulnerability testing, exploit checks, and service enumeration. It provides an excellent starting point for basic hygiene.
  * **False Positives/Negatives:** The security scoring and vulnerability checks are simplified. A **perfect score (100)** does not guarantee a device is impenetrable; it only means no obvious, common issues were found on the scanned ports.


  ** output has been generated via Gemini.. Thank you for reading. 
