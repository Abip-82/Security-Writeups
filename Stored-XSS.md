## Stored XSS writeup
Status : Fixed
Target : class.nims.com.np
Severity : High (P2)

## TL;DR
Found a stored xss vulnerability leading to full account takeover (including admins) on a university's student management portal's file upload functionality which let any student upload a public file containing executable javascript. It was confirmed as high-severity vulnerability and fixed within 24 hours. This writeup covers what stored XSS is, how I found it and confirmed it.

## What is a stored XSS? what even is an XSS??
Cross-site scripting (XSS) is a web security vulnerability that lets attackers inject malicious code—usually JavaScript—into a trusted website viewed by other users. Because the victim's browser treats the injected script as legitimate code from the site, it can steal session cookies, capture data, or perform actions as the user. XSS occurs when an application includes untrusted user input in web page output without proper validation, encoding, or sanitization. Mainly there are 3 types, being reflected xss, stored xss and dom based xss. Stored xss is when the attacker saves the malicious script in the site's database (such as a comment or profile field), and it runs whenever users view the affected page.

## Discovery
After taking permission to test the university's student management portal for security vulnerabilities, I started my search looking to land high severity vulnerabilities. After a while, I could not really find anything which seemed interesting to me. I was initially looking for SSRF but was not having any luck. I the pivoted my way to the newly implemented file upload feature which was intended for students to upload their files like notes, and other stuffs which is publicly accessible to everyone. As mentioned earlier, I was indeed testing for SSRFs so during a svg file upload, I observed the server was not really calling the external link and just displaying the raw file contents straight to the user. This sparkled the idea of testing if the javascript content of the file gets executed or not. And it did, which led to this stored XSS where the javascript would execute on the victim's browser when the victim visits the public link of the uploaded file. Since the uploaded files were also hosted in the same origin, rather than an isolated origin, it amplified the impacts even more. Furthermore, I noticed that to change the email associated with the account, the application sends verification code to the new address and not to the old address to confirm the change. This could be abused to fully takeover the victim account. How that would happen is that the attacker would extract the xsrf token from the stored xss and use that to initiate the email change to attacker controlled address via a script that would send a post/put request to email change endpoint. I confirmed that using two student accounts but could not confirm with admin or teacher account as I did not have access to those. But I mentioned it in the report and later the fixing team confirmed that it affected teacher and admin accounts too. 
After that, the attacker verifies the mail and initiates "forgot password" to change the password and completely lock out victim.

## Proof of Concept
I initially tested it in my own account and it obviously worked. But I had to make sure it works on the victim's browser too so I requested another test student account and successfully demonstrated it worked. In the video proof below, I have shown things from my own perspective.
The video poc:
https://github.com/user-attachments/assets/1ee03a0f-894e-40ab-b5ef-f41f62d27814

## Impact
An attacker with an ordinary student account could potentially upload a document containing malicious JavaScript and make it publicly accessible. If another authenticated student (or teacher or admin) visits the document, the JavaScript could execute within that vicitm's browser under the dashboard's origin.
This creates the potential for:

- Full student/teacher/admin account complete takeover.
- Unauthorized interaction with authenticated application functionality.
- Access to information exposed through same-origin application interfaces.
- Requests performed using the visiting student's authenticated browser session.
- Circumvention of normal CSRF protections through same-origin script execution.
- Abuse of functionality available to the victim's account, subject to application authorization and any additional security controls.

## Timeline
Vulnerability discovered :  11/14/2026
Vulnerability Reported   : 11/14/2026
Vulnerability Fixed      : 11/15/2026
Writeup Published        : 11/18/2026

## Remediation:
After reporting, the university's IT department acknowledged the issue as a high severity vulnerability and released the fix within 24 hours.

## Lesson/Takeaways
Always pay close attention to newly deployed features and stay flexible during testing—pivoting from an SSRF test after observing how the server rendered raw SVG files is what uncovered this vulnerability. For developers, user-uploaded files must be sanitized and isolated on a separate domain rather than the main application's origin, as serving active files like SVGs inline puts authenticated user at serious risk.





