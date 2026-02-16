# 🔐 Task 13 – Secure API Testing & Authorization Validation

## 👨‍💻 Intern Details
- **Tool Used:** Postman  

---

## 📌 Objective
The objective of this task was to test REST APIs for common security vulnerabilities including authentication flaws, authorization issues, input validation weaknesses, and rate limiting misconfigurations.

---

## 🛠 Tools Used
- Postman (Primary Tool)
- REST API (https://reqres.in)

---

## 🔍 Security Tests Performed

### 1️⃣ Authentication Testing
- Sent request with valid token → Received **200 OK**
- Removed authentication header → Received **401 Unauthorized**
- Used invalid token → Received **403 Forbidden**

---

### 2️⃣ Broken Authorization (IDOR Test)
- Modified resource ID in API endpoint  
  Example:
/api/users/2 → /api/users/3

- Checked whether unauthorized data access was possible.
- Mapped to **OWASP API1: Broken Object Level Authorization**

---

### 3️⃣ Input Validation Testing
- Sent malformed JSON and script payload:
```json
{
  "name": "<script>alert(1)</script>"
}
Observed response behavior.

Mapped to OWASP API8: Injection

4️⃣ Rate Limiting Test
Sent multiple rapid requests.

Checked for 429 Too Many Requests response.

Mapped to OWASP API4: Lack of Resources & Rate Limiting

📊 Vulnerabilities Identified
Vulnerability	OWASP API Risk	Severity
Broken Object Level Authorization	API1	High
Lack of Rate Limiting	API4	Medium
Injection / Input Validation	API8	High
