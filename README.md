# CS305
8-1 Journal: Portfolio Submission

Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
  Artemis Financial is a company that builds custom financial plans for clients covering things like savings, investments, and insurance. They asked Global Rain to help     modernize their software and improve security. Their main concern was that their RESTful API lacked strong protections, which left them open to potential security         threats.


What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
  I was able to find security issues in both the code and dependencies, like outdated libraries and missing input validation. Writing secure code is crucial because it      helps prevent data leaks, protects user information, and keeps the company’s reputation intact. Security adds long-term value by keeping systems stable and trustworthy.



Which part of the vulnerability assessment was challenging or helpful to you?
  The hardest part was reviewing third-party libraries and figuring out which versions were vulnerable and which were safe. That also ended up being really helpful it       showed me just how important it is to keep libraries updated and to understand the risks they can introduce.


How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
  I improved security by recommending library updates, adding input validation, security headers, and suggesting authentication for the API. In the future, I’d use tools    like OWASP Dependency-Check or Snyk to catch issues early, and prioritize fixes based on severity and business impact.

  
How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
  I made sure changes didn’t break anything by keeping the logic intact and testing after updates. I used static analysis and would re-scan the code to check for any new    issues introduced after refactoring.

  
What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
  I used secure coding standards from OWASP, dependency scanning tools, and manual code reviews. Practices like input sanitization, least privilege, and error handling      are things I’ll keep using in future projects.

  
Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
  This report shows that I can identify real-world security problems, explain them clearly, and offer practical solutions. It also demonstrates my ability to manage         dependencies and follow secure development practices skills any employer would value.
