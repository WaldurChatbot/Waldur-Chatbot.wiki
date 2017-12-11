## 4th iteration
### Features
1. Bot is capable of creating a virtual machine.  
2. Added following requests:  
a) get_services_by_project_and_organisation  - by asking about the providers of a specific project of an organisation  
b) get_vms_by_project_and_organisation - by asking about virtual machines of a specific project of an organisation  
c) get_private_clouds_by_organisation - by asking about private clouds of an organisation  
d) get_private_clouds_by_project_and_organisation - by asking about private clouds of a specific project of an organisation  
e) get_audit_log_by_organisation - by asking about what happened in organisation  
f) get_audit_log_by_project - by asking about what happened in project  
h) get_audit_log_by_project_and_organisation - by asking about what happened in in a specific project of organisation  
i) get_total_costs_graph - by asking about monthly costs in an organization
j) create_vm - by asking to create a vm and going through the following dialog  
3. Better corpus - the bot should now recognize more inputs and answer with correct response with higher probability  
    * If an use case should not trigger a request, try querying the request by NAME field in [Requests](../wiki/Requests), providing necessary parameters in correct order, also two names should have a non-name word between them.  
4. New, more secure, authentication system via HTTPS.  

### [Bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3ABug%20is%3Aopen)
[Fixed bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+label%3Abug+milestone%3A%224th+Iteration%22)

### Changes to scope:
#### 1. Non-functional requirements:
* Removed 6th requirement, as this is mostly dependent on chats that are being used. Also, one Telegram chatbot instance can be used in multiple private/public chats at the same time so there’s no actual reason to add this feature.  
* Changed 4th requirement, so instead of Staff member, we have other members of the organisation, as our peer reviewers noted that they could do the same things as owners… which was actually correct, just incorrectly defined.  
#### 2. Use cases:
* Added new use cases: UC-1, UC-2 and UC-20.  
* Fixed all use cases accordingly to their implementation.  
#### 3. Requests
* All requests but UC-18 are implemented, because we did not have enough time to implement this.  


## 3rd iteration
### Features
1. Bot capable of reading messages with minor mistakes or wording differences.  

2. Bot chooses most relevant response based on given input.  

3. Bot learns from training corpus and user input, which request should be invoked.  

4. The bot can now find names from input (if specified in capital case).  

5. Added following requests:  
a) Get_organisations - by asking the bot about my organisations.  
b) Get_private_clouds - by asking the bot about my private clouds.  
c) Get_services_by_organisation - by asking the bot about services of organisation.  
d) Get_vms_by_organisation - by asking the bot about virtual machines of organisation.  
e) Get_team_of_organisation - by asking about who is working in organisation.  

6. Added threshold for response confidence - if bot doesn’t find an answer with high enough confidence, it responds with “I am sorry, but I do not understand.”  

7. The bot can send data as both text and graphs (pictures), but the request for graphs (Get_totalcosts) by itself is currently still in development.  

8. The bot has a framework for user input filtering (asking multiple follow up questions to get all required data) but the request using it is currently in development (Create_vm, also  Create_vpc).

### [Bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3ABug%20is%3Aopen)
[Fixed bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?q=is%3Aissue+is%3Aclosed+label%3Abug+milestone%3A%223rd+Iteration%22)

### Changes to scope:
#### 1. Issues
* Move issues #21, #22, #24 to 4th iteration because we have further development, which is based on those issues.
#### 2. Requests
* Finally have all the requests documented that are to be solved within our scope.  
#### 3. Use cases
* "Removed" 2 initial use cases, UC1 and UC2, from our scope (not required, unimportant, no access, etc.)  
* All initial use cases have been documented.  
#### 4. Functional requirements
* Added “The bot should be able to create private cloud or virtual machine instances from user input.”

## 2nd iteration
### Features
1. The bot can be accessed via Fleep and [Telegram](http://t.me/waldur_bot) chat.  

2. The bot can be provided with a token from ETAIS.  

3. The bot can get information from Waldur API.  

4. The bot can be asked for information about the projects in ETAIS. Currently available:  
a) Names and amount of the projects within organisation - by asking the bot about “my projects”.  
b) Names and amount of the services used within organisation - by asking the bot about “my services”.  

5. The bot can answer to general sentences via ChatterBot. Depending on the input, the answers can be irrelevant.  

### [Bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3ABug%20is%3Aopen)

### Changes to requirements (as compared to 1st iteration): 
#### 1. Functional requirements
* Moved functional requirements, that described no functionality, to non-functional requirements: FR 3, 4, 6 -> NFR 4, 5, 7
* Specified functional requirement 2.2
#### 2. Non-Functional requirements
* Removed NFR 1, 2 as they were deemed untestable
* Merged NFR 6, 7 with new NFR 4
* Better wording for NFR 4
#### 3. Use cases
* Added 2 cases about data querying for actor "owner": 3 and 4
* Replaced "user" with "actor" in all use cases to avoid confusion