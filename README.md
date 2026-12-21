# SNHU-CS_305---SoftwareSecurity

**Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**

Artemis Financial is a financial services company that asked me to review and secure its RESTful web application. The client wanted the software to follow modern secure coding practices, protect sensitive financial data in transit, and stay free of known vulnerable dependencies. My job was to find the weaknesses in the existing code and refactor it without breaking its functionality.

**What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?**

I think I did well at looking past the code itself and into the dependencies, since a lot of real exposure comes from third-party libraries rather than anything the developer wrote. Coding securely matters because a single flaw in a financial application can expose customer data, trigger regulatory trouble, and cost the company its customers' trust. Software security protects the company's reputation and its bottom line, and it's far cheaper to build in than to fix after a breach.

**Which part of the vulnerability assessment was challenging or helpful to you?**

The most helpful part of the vulnerability assessment was running OWASP Dependency-Check and seeing how many issues sat in libraries I never touched directly. Getting it configured with an NVD API key was the frustrating part, but it was worth the effort once the report came back.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I added layers of security by enabling HTTPS on port 8443 with a self-signed certificate I generated through keytool, and by adding a SHA-256 checksum route so data integrity could be verified. In the future I'd pair automated dependency scanning with static analysis and the OWASP Top 10 to decide which mitigations deserve priority, starting with the highest-severity findings.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

To make sure the application stayed functional and secure, I ran the server after each change and confirmed the endpoints still responded over HTTPS. After refactoring, I ran Dependency-Check again to confirm I hadn't introduced new vulnerable components.

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

Dependency-Check, keytool, Spring Boot's security configuration, and the habit of re-scanning after every change are all things I'll carry into future work. For employers, I'd show the Practices for Secure Software Report, since it documents the refactoring decisions and shows I can find a vulnerability, fix it, and verify the fix.
