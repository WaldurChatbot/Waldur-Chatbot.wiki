In addition to steps in ReadMe, the following are also required for the app to start running locally.

## Configure back-end
#### 1. Navigate to "/Waldur-Chatbot" (back-end root directory)
#### 2. Rename [.configuration.ini](https://github.com/WaldurChatbot/Waldur-Chatbot/blob/master/.configuration.ini) to configuration.ini
#### 3. Edit configuration.ini and replace < CHANGEME > with the URL and port the application should use.

## Install chat front-end
### Install [TelegramBot](https://github.com/WaldurChatbot/TelegramBot) and/or [FleepBot](https://github.com/WaldurChatbot/FleepBot) as specified in respective ReadMe.

## Configuring chat front-end
### Fleep

#### 1. Navigate to "/Fleepbot" (front-end root directory)
#### 2. Rename [.configuration.ini](https://github.com/WaldurChatbot/FleepBot/blob/master/.configuration.ini) to configuration.ini
#### 3. Edit configuration.ini and replace < CHANGEME > the following way:
* For "user" and "pass", fill in the credentials of the Fleep account you would like to use as a bot (can be the same account which will be used for chatting with the bot!)
* For chatid, fill in the ID of the chat you are using to communicate with the bot account. The ID can be found in the URL of the chat initiated with the bot: https://fleep.io/chat?cid=<The_Chat_ID>
* Make sure the backend URL and port is the same as in backend config.

### Telegram  

#### 1. Navigate to "/TelegramBot" (front-end root directory)  
#### 2. Rename [.configuration.ini](https://github.com/WaldurChatbot/TelegramBot/blob/master/.configuration.ini) to "configuration.ini"  
#### 3. Edit "configuration.ini" and replace < CHANGEME > with your Telegram's bot HTTP API token. 
* Also make sure the backend URL and port is the same as in backend config.

#### Receiving a token and a chat for TelegramBot.
1. Open link http://t.me/BotFather to add BotFather to your Telegram.
2. Write command: /start
3. Write command: /newbot
4. Write bot’s name.
5. Write bot’s username (needs to have phrase “bot” in the end of the username).
6. Start chatting with your new bot by clicking the link provided by BotFather.
7. Copy the HTTP API token provided by BotFather.

