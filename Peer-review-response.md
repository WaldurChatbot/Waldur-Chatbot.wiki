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
