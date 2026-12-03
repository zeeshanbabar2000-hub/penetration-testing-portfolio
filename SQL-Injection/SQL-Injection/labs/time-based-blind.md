# SQL Injection — Time-Based Blind SQL Injection

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Time-Based Blind SQL Injection
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Practitioner
- **Injection Point:** TrackingId cookie
- **Database:** PostgreSQL
- **Tools:** Burp Suite Community Edition and Repeater
- **Status:** Completed

## 2. Objective

The objective of this lab was to identify a blind SQL injection vulnerability by observing time delays in the application's responses.

Unlike visible SQL injection, this technique does not depend on database errors or displayed query results. Instead, I used a database delay to determine whether an injected condition was executed.

## 3. Understanding the Technique

In time-based blind SQL injection, an attacker can use a database function to introduce a delay when a specific condition is true.

For PostgreSQL, the function `pg_sleep()` can pause query execution for a specified number of seconds.

By comparing response times, it is possible to investigate database behaviour even when the application does not display the query results.

## 4. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## 5. Testing Methodology

1. Opened the PortSwigger lab in the browser.
2. Captured a request containing the `TrackingId` cookie.
3. Sent the request to Burp Suite Repeater.
4. Modified the cookie value to test SQL injection.
5. Used a time-delay payload with PostgreSQL's `pg_sleep()` function.
6. Compared the response time with the original request.
7. Tested a conditional delay to understand how database conditions affected the response.

## 6. Payloads Used

### Basic time-delay payload

```sql
'||pg_sleep(10)--
```

This payload attempts to make PostgreSQL pause execution for approximately 10 seconds.

### Conditional time-delay example

```sql
'||(SELECT CASE WHEN (1=1) THEN pg_sleep(10) ELSE pg_sleep(0) END)--
```

This uses a condition to control whether the delay occurs.

- If `1=1` is true, the database waits for approximately 10 seconds.
- If the condition is false, the database does not introduce that delay.

### Another conditional example

```sql
'||(SELECT CASE WHEN (1=2) THEN pg_sleep(10) ELSE pg_sleep(0) END)--
```

Here, the condition is false, so the delay should not occur.

## 7. Practical Observations

During testing, I observed an approximately 10-second delay after sending the time-based payload.

This showed how database execution time could reveal information even when the application did not display database output.

I also learned why comparing normal and modified requests is important: ordinary network delays can affect response times, so a single slow response is not enough to establish SQL injection.

## 8. Result

**Status: Completed**

I completed the lab by identifying the time-based blind SQL injection behaviour through response delays.

The exercise demonstrated how database conditions can be tested using execution time instead of visible results.

## 9. Key Learning

- Understanding time-based blind SQL injection.
- Using PostgreSQL's `pg_sleep()` function.
- Testing SQL injection through the `TrackingId` cookie.
- Comparing response times in Burp Suite Repeater.
- Using conditional statements to control database delays.
- Recognising that timing differences can reveal information without visible database output.

## 10. Security Impact

Time-based blind SQL injection can allow an attacker to investigate database information even when query results and database errors are hidden from the application response.

With repeated testing, this technique may be used to extract information one condition at a time.

## 11. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input into SQL statements.
- Validate and safely handle cookie values.
- Apply least-privilege database permissions.
- Monitor unusual database response delays.
- Avoid exposing unnecessary database behaviour through application responses.
