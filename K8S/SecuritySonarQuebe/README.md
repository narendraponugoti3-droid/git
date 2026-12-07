### What is SonarQube?
SonarQube is a code quality and security tool used by developers and DevOps engineers to analyse source code and identify problems before deploying an application into production.

In simple terms:

SonarQube checks your application code and tells you:
- Are there any coding mistakes?
- Are there security vulnerabilities?
- Is the code duplicated?
- Is the code difficult to maintain?
- Are there potential bugs?
It helps developers write clean, secure, and maintainable code.


SonarQube scans your code and identifies these issues.
- Bugs
- vulnerability
- Code Smells
- Code Coverage

  ### 2. Important SonarQube terminology
``` table 
Term	                   Simple explanation
Bugs	                   Coding mistakes that can cause incorrect behaviour
Vulnerabilities	         Security weaknesses in your code
Code Smells	             Poor coding practices that make maintenance difficult
Code Duplication        	Repeated blocks of code
Code Coverage	           Percentage of code covered by tests
Quality Gate	           Conditions that code must satisfy to pass quality checks
```

### Why do we use SonarQube in DevOps?

Answer:

"We use SonarQube in CI/CD pipelines to perform static code analysis. It identifies bugs, security vulnerabilities, code smells and code duplication. We also configure Quality Gates to ensure that code meets the required quality standards before it proceeds towards deployment."
