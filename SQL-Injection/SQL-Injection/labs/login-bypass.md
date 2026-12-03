# SQL Injection — Login Bypass

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Authentication Bypass
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Injection Point:** Login username parameter
- **HTTP Method:** POST (login form)
- **Tool:** Burp Suite Community Edition
- **Status:** Pending practical verification

## 2. Objective

The objective is to exploit an SQL injection vulnerability in the application's login function.

Normally, the application checks both the username and password before allowing access.

The goal is to manipulate the SQL query so that the application logs in as the `administrator` user without knowing the correct password.

## 3. Understanding the Original SQL Query

A simplified example of the login query is:

```sql
SELECT * FROM users
WHERE username = 'wiener'
AND password = 'bluecheese';
```

### Query explanation

- `SELECT *` retrieves all columns from the matching record.
- `FROM users` identifies the users table.
- `username = 'wiener'` checks the supplied username.
- `password = 'bluecheese'` checks the supplied password.
- Both conditions must normally be true for a matching record.

The vulnerability occurs when user input is inserted into the SQL query without safe parameterization.

## 4. Tools Required

- Burp Suite Community Edition
- Web browser
- PortSwigger Web Security Academy

Burp Suite Community Edition is sufficient. Repeater can be used to modify and resend the login request.

## 5. Testing Methodology

1. Open the official PortSwigger lab.
2. Visit the login page.
3. Enter a normal username and an arbitrary password.
4. Submit the login form.
5. Open Burp Suite and locate the login request in HTTP history.
6. Send the request to Repeater.
7. Identify the `username` parameter.
8. Replace its value with the official SQL injection payload.
9. Keep an arbitrary password in the password parameter.
10. Send the modified request.
11. Check the response and browser session to verify whether the administrator account was accessed.

Example request format:

```http
POST /login HTTP/2
Content-Type: application/x-www-form-urlencoded

username=wiener&password=example
```

This is an illustrative request format. The actual request may contain additional headers and cookies.

## 6. Main Working Payload

**Official PortSwigger solution:**

```sql
administrator'--
```

Enter this value in the username field and use an arbitrary password.

### Payload explanation

- `administrator` specifies the target username.
- `'` closes the SQL string containing the username.
- `--` starts an SQL comment, causing the remaining query text to be ignored in this context.

### Modified query concept

```sql
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = 'example';
```

The comment prevents the remaining password condition from being evaluated as part of the SQL statement.

The query can therefore return the administrator record without checking the supplied password.

## 7. Additional Payload Examples

These are illustrative variations for learning. They are not confirmed as tested in this specific lab.

### Example 1 — Comment with whitespace

```sql
administrator'-- 
```

Explanation:

- Closes the username string.
- Uses the SQL comment marker.
- The trailing whitespace can matter because some SQL databases require whitespace after `--`.

### Example 2 — MySQL comment marker

```sql
administrator'#
```

Explanation:

- `#` is a comment marker in MySQL.
- It can cause the remaining query text to be ignored.
- This is database-specific and is not the official lab payload.

### Example 3 — Boolean condition

```sql
' OR '1'='1'--
```

Explanation:

- `'` closes the original string.
- `OR` introduces another condition.
- `'1'='1'` is always true.
- `--` comments out the remaining query.

This is a general SQL injection example, not a confirmed working payload for this lab.

**Important:** Use the official payload as the primary solution. Alternative examples depend on the application's query structure and database behaviour.

## 8. Expected Observations

When the official payload works:

- The application accepts the modified login request.
- The password condition is bypassed.
- The browser receives an authenticated session.
- The account page identifies the logged-in user as `administrator`.
- PortSwigger displays the lab as solved.

## 9. Result

Complete this section after practical testing:

- **Payload used:** Record the exact payload.
- **Injection location:** Username parameter.
- **Password supplied:** Record that an arbitrary password was used.
- **Response observed:** Record the HTTP response or redirect.
- **Account accessed:** Confirm whether the administrator account opened.
- **Lab status:** Record whether PortSwigger displayed "Lab Solved".

Do not report a successful login until you have personally verified it.

## 10. Key Learning

- Understanding SQL injection in login functionality.
- Understanding how SQL comments affect query execution.
- Recognising authentication bypass vulnerabilities.
- Using Burp Suite Repeater to modify HTTP requests.
- Understanding how unsafe SQL construction can compromise accounts.

## 11. Security Impact

A successful authentication bypass can allow an attacker to access another user's account without knowing their password.

If the affected account has administrator privileges, the impact can be severe.

## 12. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input into SQL statements.
- Use secure password hashing and verification.
- Enforce authentication and authorization on the server side.
- Apply least-privilege database permissions.
- Monitor unusual login activity and database errors.

---

**Practice Environment:** PortSwigger Web Security Academy.

All testing must be performed in authorised training environments.

**Documentation note:** The official solution is separated from illustrative payload examples. Only personally verified results should be reported as completed practical work.
