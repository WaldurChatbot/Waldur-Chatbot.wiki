## 3rd iteration
### Features
1. New requests.  

2. Machine learning...  

### [Bugs](https://github.com/WaldurChatbot/Waldur-Chatbot/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3ABug%20is%3Aopen)

### Changes to scope: 
#### 1. Requests
* Finally have all the requests documented that are to be solved within our scope  
#### 2. Use cases
* "Removed" 2 initial use cases, UC1 and UC2, from our scope (not required, unimportant, no access, etc.)  
* Added some use cases ...  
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