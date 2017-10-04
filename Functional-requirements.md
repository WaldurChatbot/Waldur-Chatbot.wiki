
1. The bot should respond to any input it receives. **[UC1](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc1-asking-for-information-about-global-cloud-service-data), [UC2](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc2-asking-for-information-about-monetization-and-not-giving-enough-details)**
    1) If the bot doesn’t understand the input, it should ask for more simplified input. **[UC1](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc1-asking-for-information-about-global-cloud-service-data)**
    2) If the bot understands the input, it should respond with correct information. **[UC1](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc1-asking-for-information-about-global-cloud-service-data), [UC2](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc2-asking-for-information-about-monetization-and-not-giving-enough-details)**
    3) If the bot needs more information to find an answer, it should ask for more information. **[UC2](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc2-asking-for-information-about-monetization-and-not-giving-enough-details)**
    4) The bot should use a text recognition API to understand the input.
2. The bot should be able to send users data in different ways:
    1) The data can be sent as a text message. **[UC1](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc1-asking-for-information-about-global-cloud-service-data), [UC2](https://github.com/m2rtk/Waldur-Chatbot/wiki/Use-cases#uc2-asking-for-information-about-monetization-and-not-giving-enough-details)**
    2) The data can be sent as a graph + accompanying text, if it helps to represent the data better. 
3. There are 2 kinds of users
    1) Owners - clients, who are using the cloud platform. They can query about the platforms they are authorised to.
    2) Staff - managers of the cloud platform service, they can query about general usage, but also owner specific information (like in 3.i)
4. The users have to authenticate themselves before being able to query information from the bot.
5. The bot should be able to query the data from the Waldur REST API.
6. The main bot logic should be a separate complete package that can be easily integrated with Fleep (and later with Slack + Rocketchat)
7. The bot should be able to create graphs from queried data (if the graph is deemed helpful).