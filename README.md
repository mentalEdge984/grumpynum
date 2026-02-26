# grumpynum - Hybrid Subdomain Enumerator 🌐

**grumpynum** is a high-speed, hybrid subdomain enumeration tool designed for penetration testers and bug bounty hunters. It combines passive public ledger scraping (Certificate Transparency logs) with an aggressive, multi-threaded DNS resolution engine to map out an organization's hidden attack surface.

### ⚠️ LEGAL DISCLAIMER
**This tool is strictly for educational purposes and ethical security testing.** You may only use `grumpynum` against systems, networks, and domains that you personally own, or for which you have **explicit, written permission** to test. Any illegal or malicious use of this tool is strictly prohibited. The author assumes absolutely no liability and is not responsible for any misuse, damage, or legal consequences caused by this software. Use at your own risk.

---

## 🔥 Features
* **Passive Discovery:** Automatically scrapes `crt.sh` to find unlisted, hidden subdomains via SSL/TLS certificate logs.
* **Active DNS Brute-Forcing:** Bypasses slow HTTP requests by utilizing transport-layer DNS socket resolution for blazing speed.
* **Smart Input Sanitization:** Automatically strips illegal characters (like `.htaccess`) from web directory wordlists to prevent DNS resolver crashes.
* **Auto-Deduplication:** Merges passive and active results into a unified mathematical set, ensuring no domain is queried twice.
* **Pipeline Ready:** Includes a Quiet Mode (`-q`) that strips all banners and outputs raw URLs for easy piping into other tools like `nmap` or `httpx`.
* **Smart Output Routing:** Automatically drops clean, comma-separated log files directly onto the user's Desktop.

## 🛠️ Installation

Clone the repository and move the script into your system binaries so it can be run globally from any terminal:

```
git clone [https://github.com/yourusername/grumpynum.git](https://github.com/yourusername/grumpynum.git)
```
```
cd grumpynum
```
```
sudo cp grumpynum.py /usr/local/bin/grumpynum
```
```
sudo chmod +x /usr/local/bin/grumpynum
```
## Usage
# Standard Hybrid Scan(Passive + Active):
```
grumpynum - example.com -w /path/to/wordlist.txt
```

# High-Speed Scan (increased threads):
```
grumpynum - example.com -w /path/to/wordlist.txt -t [number of threads]
```

# Quiet Mode(For piping directly into network scanners):
```
grumpynum -d example.com -q | nmap -iL -
``` 

# Skip Passive Scraping (Active DNS Brute-Force Only):
```
grumpynum -d example.com --skip-passive
```
