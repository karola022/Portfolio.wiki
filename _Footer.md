# 1.	Introduction
The main objective of the testing activities is to provide stakeholders with information on the quality of the tested product. The prepared document contains key information about the testing activities, including all software components that will be verified and the types of tests that will be conducted.

# 2.	Scope of the tests
Types of tests performed:
• Unit
• Functional
• Performance

 Types of tests that will not be conducted:
• Automated tests (insufficient budget at the testing stage)

# 3.	Test objects
The component subjected to testing is the search engine from the Airbnb.pl homepage, taking into account the entire filtering logic for the appropriate fields.

# 4.	Criteria for passing/failing tests
• Execution of designed test cases
• Server response time does not exceed 1s

# 5.	Input/output criteria
Input criteria
• The implementation phase of the search engine is completed.
• Working and configured test environment.
• Access to a virtual, functioning, and configured virtual machine.

Output criteria
• All test cases have been successfully completed.
• The component meets all established assumptions from the attached documentation.

# 6.	List of functionality requirements to be tested
Include all documentation, user stories, scenarios, etc.

# 7.	Test environment
• Test server
• Windows 10 Home 64-bit system
• Browsers participating in the tests: Firefox, Edge, Opera, Safari

# 8.	Testing schedule
Conducting functional tests
• Verification of functionality based on user stories - 3.5h
• Execution of previously designed test cases - 1h
• Verification of the backend layer

Conducting performance tests
• Verification of response time
• Verification of the maximum number of requests at which the search engine works stably

# 9.	Test report
• List of implemented test cases with statuses
• Measurements from performance tests
• Reports from tests

# 10.	Tools used in tests
• Jmeter
• TestLink
• Jira
• Browserstack

# 11.	Incident/bug management
In the testing process, each detected bug should be appropriately reported to the Jira system. This should take into account the bug priority, the assigned person (developer), and the component to which the problem applies. According to the flow adopted, such a problem should be fixed by the developer and go to retesting.

# 12.	Roles and responsibilities
Karolina Kowalczyk - designing test cases,
execution of test cases
XYZ - implementation of automated test scripts
