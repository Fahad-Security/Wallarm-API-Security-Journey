# Lab 03: Enumeration and Rate Limiting Failure 🚀

## 🎯 Lab Objectives
* Discover valid system entities (Users, IDs) through API enumeration.
* Test the API's resilience against high-frequency automated requests (Rate Limiting).

## 🛠️ Tools & Techniques
* **Tool:** Postman Collection Runner.
* **Method:** Data-driven testing using CSV/JSON files to automate enumeration.
* **Vulnerabilities Tested:**
    * **API2: Broken Authentication:** Testing for no rate limiting on login/sensitive endpoints.
    * **API1: BOLA/IDOR:** Enumerating resource IDs to find unauthorized access points.

## 🔍 Technical Implementation
1. **Preparation:** Configured a dataset (`enumeration_data.json`) containing potential usernames and IDs.
2. **Execution:** Used the **Postman Runner** to iterate through 30+ test cases automatically against the target API.
3. **Observation:** Analyzed the response times and status codes to identify if the API blocks rapid requests or allows unlimited attempts.

## 💥 Findings & Security Impact
* **Information Disclosure:** Verbose error messages during enumeration leaked valid user accounts.
* **Resource Consumption:** The lack of Rate Limiting allows for automated Brute Force attacks, potentially leading to account takeover or Denial of Service (DoS).

## 🛡️ Professional Remediation
* **Implement Rate Limiting:** Restrict the number of requests per IP/User within a specific timeframe.
* **Account Lockout:** Temporarily lock accounts after multiple failed authentication attempts.
* **Generic Errors:** Use uniform error messages (e.g., "Invalid credentials") to prevent user enumeration.
