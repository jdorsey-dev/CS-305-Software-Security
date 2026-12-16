# CS-305 Software Security

## Client and Software Requirements

Artemis Financial is a company that helps customers with financial planning, including retirement, savings, investments, and insurance. The company wanted to improve the security of its software and make sure that sensitive financial information could be shared securely.

## Identifying Software Vulnerabilities

I think one thing I did well was looking for vulnerabilities in both the Java code and the libraries the application depended on. Writing secure code is important because even a small mistake could expose sensitive information or cause problems for customers. For a financial company especially, good software security helps maintain customer trust.

## Challenges During the Vulnerability Assessment

One of the more challenging parts was understanding the results from OWASP Dependency-Check. I learned that just because a vulnerability appears in a report does not necessarily mean it can be exploited in that particular application. Looking into the individual vulnerabilities helped me understand which issues needed to be prioritized and why.

## Increasing Layers of Security

I added HTTPS to protect communications and used SHA-256 to generate checksums that could help detect changes to data. I also kept the keystore password outside of the source code. In future projects, I would use dependency scanning, manual code reviews, and security advisories to identify vulnerabilities and determine which mitigation techniques to use.

## Functional and Security Testing

After refactoring the code, I ran the application and verified that the checksum was correct and that the connection used HTTPS. I also ran six automated tests, all of which passed. I compared the Dependency-Check reports from before and after refactoring to make sure my changes had not introduced any new dependency vulnerabilities.

## Resources and Tools

Some of the most useful tools I worked with during this course were OWASP Dependency-Check, Maven, Eclipse, Java Keytool, and JUnit. I also learned the importance of reviewing third-party dependencies, keeping sensitive information out of source code, and retesting software after making changes.

## Demonstrating My Skills

I would show future employers my completed Artemis Financial Practices for Secure Software Report. It demonstrates my ability to identify security concerns, implement security measures, test an application, and document my work. It also shows how I approached troubleshooting when something did not work as expected.

