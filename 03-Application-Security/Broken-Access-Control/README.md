

\# Security Finding 001: Broken Access Control



\## 1. Vulnerability

Broken Access Control (IDOR)



\## 2. Description

Broken Access Control occurs when an application allows users to access information or functionality they are not authorised to access.



An example is a customer changing an appointment ID in a URL and accessing another customer's booking.



\## 3. Potential Impact

\- Exposure of private customer information.

\- Unauthorised viewing or modification of appointments.

\- Loss of customer trust.

\- Potential privacy and compliance consequences.



\## 4. Recommended Mitigation

\- Enforce server-side authorisation checks.

\- Verify that users can only access records they are permitted to access.

\- Avoid trusting user-supplied record identifiers as proof of permission.

\- Test access controls for every sensitive API endpoint.



\## 5. Relevant Technology

\- ASP.NET Core

\- REST APIs

\- C#

\- Authentication and authorisation



\## 6. Learning Status

This is a theoretical security case study.

No vulnerability has been confirmed in a live application.



