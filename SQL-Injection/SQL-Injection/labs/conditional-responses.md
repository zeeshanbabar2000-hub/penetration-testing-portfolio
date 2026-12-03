# Blind SQL Injection — Conditional Responses

## 1. Lab Overview

- **Category:** Blind SQL Injection
- **Technique:** Conditional Responses
- **Platform:** PortSwigger Web Security Academy
- **Injection Point:** `TrackingId` cookie
- **Tools:** Burp Suite Community Edition and Repeater
- **Status:** Completed

## 2. Objective

The objective of this lab was to identify a blind SQL injection vulnerability by observing differences in the application's responses when SQL conditions evaluated as true or false.

The application did not display database query results directly. Instead, I used changes in its response to investigate database information.

## 3. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## 4. Testing Methodology

1. Opened the PortSwigger lab in the browser.
2. Captured a request containing the `TrackingId` cookie.
3. Sent the request to Burp Suite Repeater.
4. Modified the cookie value with SQL conditions.
5. Compared the responses from true and false conditions.
6. Used conditional checks to investigate the administrator account.
7. Tested password length and individual password characters by changing the SQL conditions.

## 5. Main Payloads

**True condition**

```sql
' AND '1'='1
```

**False condition**

```sql
' AND '1'='2
```

The first condition is always true, while the second is always false. Comparing the application responses helped identify the SQL injection behaviour.

## 6. Payload Explanation

**True condition — `' AND '1'='1`**

- `'` closes the original string.
- `AND` adds another condition to the SQL query.
- `'1'='1` always evaluates to true.

**False condition — `' AND '1'='2`**

- `'` closes the original string.
- `AND` adds another condition.
- `'1'='2` always evaluates to false.

The different results can cause the application to return different responses.

## 7. Additional Boolean Condition Examples

These examples demonstrate other true and false conditions.

**Example 1 — Always true**

```sql
' AND '2'='2
```

**Example 2 — Always false**

```sql
' AND '2'='3
```

**Example 3 — String comparison (true)**

```sql
' AND 'abc'='abc
```

**Example 4 — String comparison (false)**

```sql
' AND 'abc'='xyz
```

The exact payload syntax depends on the application's SQL query structure and database.

## 8. Practical Observations

- The true and false conditions produced different application responses.
- I observed differences in response content and response length.
- The response included a visible “Welcome back” message when the tested condition was true.
- I compared password-length conditions and identified the administrator password length as 20 characters.
- These response differences allowed me to investigate database information without directly viewing query results.

## 9. Result

**Status: Completed**

I completed the PortSwigger conditional-responses blind SQL injection lab using Burp Suite Repeater.

I used Boolean conditions to identify the vulnerability, compare application responses, and investigate the administrator password length.

## 10. Key Learning

- Understanding blind SQL injection through conditional responses.
- Testing true and false SQL conditions.
- Modifying HTTP cookies during security testing.
- Using Burp Suite Repeater to compare server responses.
- Investigating password characteristics through Boolean conditions.
- Recognising information leaks in application behaviour.

## 11. Security Impact

Blind SQL injection can allow an attacker to extract information from a database even when the application does not display query results.

By repeatedly testing conditions and observing responses, an attacker may discover account details and other sensitive information.

## 12. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Validate and safely handle cookie values.
- Apply least-privilege database permissions.
- Avoid exposing database-dependent response differences unnecessarily.

**Practice Environment:** PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.
