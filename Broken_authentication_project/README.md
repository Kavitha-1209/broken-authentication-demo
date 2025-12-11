\# Broken Authentication Demonstration



This project showcases a simple example of broken authentication, where a protected page can be accessed without proper login checks. It includes:



\## 1. Vulnerable Implementation

\- `login.html` – fake login page with no backend validation.

\- `home.html` – protected page that can be directly accessed.

\- Proof screenshot: `direct-access-proof.png`



\## 2. Secure Implementation

\- `home\_secure.html` – simulated fix with session check blocking direct access.

\- Proof screenshot: `secure-page-blocked.png`



\## 3. Report

\- `report.txt` explains the vulnerability, impact, mitigation, and proof of fix.



\## How to Run

1\. Open `login.html` to simulate login.

2\. Open `home.html` to observe the vulnerability.

3\. Open `home\_secure.html` to see the secure version block direct access.

