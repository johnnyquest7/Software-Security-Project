# Software-Security-Project
A summary of the RESTful web service application I made modifications to and the overall project itself.



Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
Which part of the vulnerability assessment was challenging or helpful to you?
How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?


Artemis Financial is a financial consulting company that was seeking to expand security operations on their webpages. 
The need for a secure connection is paramount for a company that often works with peoples private financial information.
Upon reviewing the code for the clients RESTfull web app, I determined the appropriate methods to setup a hash checksum 
for the information to be added to the webpage. The code was performed with throw/catch blocks to ensure that errors in
generating the checksum would be caught, thus preventing future code from crashing the service. It's important to code
with strict guidelines to prevent a compounding of errors that could lead to down time for a website or application.
  Improving the application involved a few steps, starting with running a dependency check tool. In this case, it was 
  the OWASP Maven plugin running in Eclipse to compile a list of the security flaws across all of the applications packages.
  This tool lets us see what pieces of the project needed to be updated or modified to prevent vulnerabilities in the code. 
