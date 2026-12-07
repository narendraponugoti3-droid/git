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


<img width="668" height="357" alt="image" src="https://github.com/user-attachments/assets/48900341-3bcf-4638-a916-72038d01f784" />


### Install SonarQube in VM 
$docker run -d --name sonarqube -e SONAR_ES_BOOTSTRAP_CHECK_DISABLE=true  -p 9000:9000 sonarqube:latest 
$docker ps 
login using VM pulbic IP address:9000
default user name and passowrd : admin 


In Sonarqube  --> CLick AzureDevops ---> Create a Configuration 

<img width="921" height="404" alt="image" src="https://github.com/user-attachments/assets/160bd018-c180-47bf-9397-e7aa41506166" />

Personal Access Token  --> Click AzureDevops ---> 

<img width="639" height="214" alt="image" src="https://github.com/user-attachments/assets/ffb56cdf-a331-467e-971f-29a854c74150" />

Click NEW Token 
<img width="727" height="218" alt="image" src="https://github.com/user-attachments/assets/826a0d52-b8a0-42ff-90e4-9623ca4a85a2" />

<img width="780" height="363" alt="image" src="https://github.com/user-attachments/assets/e61e3145-d76d-4cc9-b3ba-50bd8bc0c1e6" />


Once Done , we can see all your proejcts 
<img width="882" height="205" alt="image" src="https://github.com/user-attachments/assets/55c6add5-ed8a-4146-aaf4-850e62527582" />

Click Import  --> select Follows the instances default 
<img width="1129" height="568" alt="image" src="https://github.com/user-attachments/assets/744b4c89-e0fd-4005-93b4-8bd2815d2475" />

<img width="884" height="182" alt="image" src="https://github.com/user-attachments/assets/71c88aaa-70ab-49f1-b4d9-6ed49d6d3750" />

<img width="885" height="348" alt="image" src="https://github.com/user-attachments/assets/c895de14-2888-4cf3-9119-14f8862d8e66" />

Go To Azure Devops Marketplace  --> Browse MarketPlace --> SonarQube Server --> get Install 
GO to Project Settings --> Service COnnection --> New Service Connection --> SonarQube Server 
<img width="247" height="382" alt="image" src="https://github.com/user-attachments/assets/87d29ec4-d238-417c-9a2c-a6398666d69b" />



Token  --> get the Token from SonarQube 
<img width="718" height="325" alt="image" src="https://github.com/user-attachments/assets/138576b6-ef29-4289-b277-04c81fd59d14" />

Add the new Task in Pipeline 
<img width="394" height="801" alt="image" src="https://github.com/user-attachments/assets/94834953-1170-49ca-be7f-da5694747790" />

<img width="490" height="238" alt="image" src="https://github.com/user-attachments/assets/a226c85b-f91f-4ef7-b6e1-7e6ad1615d18" />

Then we can clone the Quality Gate then we can add more quality standards 

If Code Quality is fail at SonarQube , we should stop the publishBuild , we need to install SonarQube Quality build in marketplace and install it 
So Task another Task 
<img width="821" height="223" alt="image" src="https://github.com/user-attachments/assets/8675952a-488c-48b3-8116-cb6c84360c93" />
<img width="488" height="77" alt="image" src="https://github.com/user-attachments/assets/bf11c6dc-c0ad-49de-a477-f7a5af4ab818" />

