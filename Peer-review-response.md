## Peer review we received
https://www.dropbox.com/s/775oqwznqb45mmn/WaldurChatbot_Peer_Review.pdf?dl=0 
## Installation 

1. When going to the repository page, it is unclear which requirements and from where need to be install with pip.  
    * instead of “pip install -r requirements.txt” say “pip install -r [pathOfProjectOnYourPC]\requirements.txt”  
**We have changed the README now accordingly: “in project’s module root”.**  
    * Mention that you need to be in the folder where your pip.exe is when calling that command  
**There are multiple ways installing packages with PIP, depending on the system, this was just an example. So we stated in README that it’s an example. :)**  

2. When continuing with setting up local project, it is unclear what URL and port application you should replace to configuration.ini  
    * Mention an example of port and URL that could be used, such as the one the team uses among themselves.  
**The example was already defined in backend configuration file. There should be no need to tell any URL as an example for this, as the person running the system should be capable the figure it out on its own. As an example port was already defined, we are not going to change anything for this.**  
3. In configuring the Fleep frontend part, it is unclear if the credentials to be used should be from a certain account already made (such as ETAIS which is something the team shared with us) or if this is the place to choose any username and password  
    * Clarify what is meant by “user” and “pass”, for example “For “user” and “pass” write down your Fleep username and password  
**Added declaration “Fleep” for the word “account” in the tutorial.**  

4. In Fleep frontend configuration, it seems that you need the chat-id to start the conversation with the bot but you get the id from the conversation with the bot.  
    * Add another step before this one, saying: “Create a new conversation with waldur.chatbot@fleep.io” in Fleep. Then the link in the instructions makes sense  
**It was already defined correctly in the same sentence.**  

5. What should I do in Fleep after completing the tasks in “Setting up local project” wiki page?  
    * Add a bulletin: Use your python.exe to run run.py from WaldurChatbot and then to run fleepbot.py from Fleepbot  
**Fixed in the readme.**  
6. If using Python 3.6 and newest pip installed from Anaconda, then after completing the backend and Fleep frontend steps from instructions the chatbot is running, but it is repeating some commands on a loop. 
    * If using Python 3.5 and run is called in PyCharm, not command line, then it works. This is only for Fleep, Telegram works for both versions.  
**Support for Fleep chat has been discontinued. (This will be documented in the release notes)**

## Acceptance test 
1. Currently 	the 	list 	of 	features 	in 	the 	3rd 	iteration 	release 	notes 
(https://github.com/WaldurChatbot/Waldur-Chatbot/wiki/Release-notes#3rd-iteration) contain some that are not included in the main functional requirements 
(https://github.com/WaldurChatbot/Waldur-Chatbot/wiki/Functional-requirements).  

**Features != Requirements, all features do not need a requirement either.**

2. The Fleep link (https://fleep.io/chat?cid=G0xzIA-BQq2iiADMqjZuZA) to the live version leads to a chat that does not work. The bot does not reply at all, the chat says that Waldur-Chatbot was last active on Wednesday (this is 22.11, tested 25.11).  

**That’s one of the reasons we are planning to discontinue the support for Fleep for now, as the Fleep API documentation is lacking essential information to fix these kind of issues.**

3. There is no requirement or use case for the situation where you haven’t send the token. Although the bot responds in a way it is described in application functionality (see Image 2) .(https://github.com/WaldurChatbot/Waldur-Chatbot/wiki/Application-functionality).  

**We have implement a new system for authentication, and will make a use case for it, thanks. Otherwise, sending a wrong token is not our problem. We just have to ensure that the system will not crash. Tokens are tested by accessing the API during requesting from the API, as the tokens expire over time.**

4. All the use cases listed above (except UC-6) have defined that the actor is the owner. That means the functionalities should be available only to owners. From the response in UC-8 (see Image 6) we can see that we are not included to the owners list, so it means that either the response is incorrect (the reviewers should also be in the list as owners) or we actually shouldn’t have the right to get any response to our questions in the cases where the actor should be owner. But the case of limited access is not covered by the use cases.  

**We do not have access to test limited cases, which is why we will probably remove this requirement for fourth iteration.**

## Code review 
1. When using Python 3.5(as suggested in wiki) we had ‘F prefix error’ for example in file Waldur-Chatbot/backend/waldur/resources.py  
    * log.info(f"Query initialized with {{query: '{self.query}', token: '{obscure(self.token)}'}}") had to be changed into log.info("Query initialized with {{query: '{self.query}', token: '{obscure(self.token)}'}}")  
**We forgot to change the readme file that py3.5 is not supported since: [d501c95](https://github.com/WaldurChatbot/Waldur-Chatbot/commit/d501c95061c28a58d850f3149918bfbac8138d0d)**

## List of Bugs
* IndexOutOfBoundsError  

**Fleep is not supported anymore, not going to fix this within this project.**

* Fleepbot Loop  

**That does not look like a loop. That looks like the case when the bot receives all new requests called during the bot's downtime. So not a bug? We can not test it to verificate that it is not a bug, without having further information, like the correct log file or previous messages from the chat.**

* Does not validate token, when entered  

**Not a bug, because the bot is not meant to validate the token, when it receives the token.**

* [UC-4](../wiki/Use-cases#uc-4), the chat does not recognise the organisation name
* [UC-5](../wiki/Use-cases#uc-5), chatbot doesn’t understand question
* [UC-8](../wiki/Use-cases#uc-8), the chat does not recognise the organisation name

**All these bugs were caused by a known issue and this issue was fixed with commit [8ec7b5b](https://github.com/WaldurChatbot/Waldur-Chatbot/commit/8ec7b5bad6b5a895e9363da70a3a2c7c9dee896e).**

* [UC-4](../wiki/Use-cases#uc-4), the chat answers in case of incorrect organisation name

**This input is considered by the bot as get_services request, not as get_services_by_organisation request. As it is not searching for any name in that request, the answer is actually correct. If explicitly asking for services of an organisation, the bot answers correctly: "!Please give me my services in organisation McDonalds" -> "Sorry, I wasn't able to find an organisation's name in your request! Please write it out capital case!". This confusion may be avoided by improving the training corpus of the bot, for which we have issue #55.**