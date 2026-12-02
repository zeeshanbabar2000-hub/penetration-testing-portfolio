# Blind SQL Injection — Conditional Responses

## 1. Lab Overview

- **Category:** Blind SQL Injection
- **Technique:** Conditional Responses
- **Platform:** PortSwigger Web Security Academy
- **Status:** Completed

## 2. Objective

The objective was to identify a blind SQL injection vulnerability by observing how the application's response changed when SQL conditions evaluated as true or false.

## 3. Tools Used

- Burp Suite
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## 4. Testing Methodology

1. Opened the lab website in the browser.
2. Intercepted a request using Burp Suite.
3. Located the `TrackingId` cookie in the HTTP request.
4. Sent the request to Burp Suite Repeater.
5. Modified the cookie value to test SQL conditions.
6. Compared the application's responses.

## 5. Payloads Used

**True condition:**

```sql
' AND '1'='1
```

**False condition:**

```sql
' AND '1'='2
```

## 6. Payload Explanation

**True condition — `' AND '1'='1`**

- `'` attempts to close the original string value.
- `AND` adds another condition to the SQL query.
- `'1'='1` is always true.
- The application response can indicate that the condition evaluated successfully.

**False condition — `' AND '1'='2`**

- `'` attempts to close the original string value.
- `AND` adds another SQL condition.
- `'1'='2` is always false.
- The application response can differ because the condition is false.

## 7. Observations

- The true and false conditions produced different application responses.
- I observed a difference in response length.
- Comparing these responses helped identify the behavior of the SQL injection vulnerability.

## 8. Result

Successfully completed the PortSwigger conditional-responses blind SQL injection lab using Burp Suite Repeater.

## 9. Key Learning

- Understanding blind SQL injection.
- Testing true and false SQL conditions.
- Modifying HTTP cookies during security testing.
- Using Burp Suite Repeater to compare server responses.
- Identifying vulnerabilities through indirect application behavior.

## 10. Security Recommendation

Developers should use parameterized queries (prepared statements) instead of dynamically building SQL queries with untrusted input.

---

*All testing was performed in an authorized PortSwigger Web Security Academy training environment.*
