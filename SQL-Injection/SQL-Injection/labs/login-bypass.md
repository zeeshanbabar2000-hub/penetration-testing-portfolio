# SQL Injection — Login Bypass

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Authentication Bypass
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Injection Point:** Login username parameter
- **Tool:** Burp Suite Community Edition
- **Status:** Completed

## 2. Objective

The objective of this lab was to bypass the login process by exploiting an SQL injection vulnerability.

I tested whether the application's login query could be manipulated to access the administrator account without knowing its password.

## 3. Understanding the Login Query

A simplified version of the application's SQL query looks like this:

```sql
SELECT * FROM users
WHERE username = 'wiener'
AND password = 'bluecheese';
```

The application checks the supplied username and password against the database. Both conditions normally need to match before the user can log in.

The vulnerability occurs when user input is directly included in the SQL query without proper parameterization.

## 4. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## 5. Testing Methodology

1. Opened the PortSwigger lab and visited the login page.
2. Entered a normal username and an arbitrary password.
3. Intercepted the login request using Burp Suite.
4. Sent the request to Repeater.
5. Located the username parameter.
6. Modified the username value with the SQL injection payload.
7. Sent the modified request.
8. Checked the login response and authenticated session.

## 6. Payload Used

The payload used for the login bypass was:

```sql
administrator'--
```

I placed this value in the username parameter and supplied an arbitrary password.

### Payload Breakdown

- `administrator` identifies the account I wanted to access.
- `'` closes the original SQL string.
- `--` comments out the remaining part of the SQL query.

### Modified Query

The query can be understood as:

```sql
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = 'example';
```

The SQL comment causes the password condition after it to be ignored. This allows the query to return the administrator record without checking the supplied password.

## 7. Additional Payload Examples

These examples show other SQL comment and Boolean techniques.

**Example 1 — Comment with whitespace**

```sql
administrator'-- 
```

The trailing whitespace is relevant because some SQL databases require whitespace after the `--` comment marker.

**Example 2 — MySQL comment marker**

```sql
administrator'#
```

In MySQL, `#` can be used to comment out the remaining query.

**Example 3 — Boolean-based condition**

```sql
' OR '1'='1'--
```

The condition `'1'='1'` is always true. This is a general SQL injection example and depends on the application's query structure.

## 8. Practical Observations

During this lab, I used Burp Suite Repeater to modify the login request and test the username parameter.

The important part of the test was understanding how the SQL comment marker affected the remaining password condition and how this could lead to authentication bypass.

## 9. Result

**Status: Completed**

The lab demonstrated how an SQL injection vulnerability in a login form can allow access to an account without its correct password.

## 10. Key Learning

- Identifying SQL injection in login functionality.
- Understanding how SQL comments affect query execution.
- Bypassing authentication through unsafe SQL query construction.
- Modifying login requests with Burp Suite Repeater.
- Understanding the security impact of authentication bypass.

## 11. Security Impact

A login bypass vulnerability can allow an attacker to access another user's account without knowing the correct password.

If the affected account has administrator privileges, the vulnerability can have a serious impact on the application.

## 12. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Use secure password hashing and verification.
- Enforce authentication and authorization on the server side.
- Apply least-privilege database permissions.
- Monitor unusual login activity.
