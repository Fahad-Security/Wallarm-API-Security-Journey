# Lab 02: Reconnaissance & Secrets Exposure 🕵️‍♂️

## 🎯 Objective
Identify sensitive information leakage through API error messages and stack traces.

## 🛠️ Technique: Error Triggering (500 Internal Server Error)
By sending malformed requests to specific endpoints, I successfully triggered a Python stack trace.

## 🔍 Discovery & Impact
The leaked stack trace exposed critical internal information:
- **Environment:** Python 3.11.
- **Internal Path:** `/app/app/endpoints/debug.py`.
- **Vulnerability:** Excessive Data Exposure via verbose error messages.

## 🛡️ Remediation
- Disable debug mode in production environments.
- Implement generic error messages to prevent internal path disclosure.
