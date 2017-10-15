## Configuring chat front-end for personal use
### Fleep

#### 1. Navigate to "/Fleepbot" (front-end root directory)
#### 2. Rename ".configuration.ini" to "configuration.ini"
#### 3. Edit "configuration.ini" and replace <CHANGEME> the following way:
##### 3.1 For "user" and "pass", fill in the credentials of the account you would like to use as a bot (can be the same account which will be used for chatting with the bot!)
##### 3.2 For chatid, fill in the ID of the chat you are using to communicate with the bot account. The ID can be found in the URL of the chat initiated with the bot: https://fleep.io/chat?cid=<The_Chat_ID>

### Telegram  

#### 1. Navigate to "/TelegramBot" (front-end root directory)  
#### 2. Rename ".configuration.ini" to "configuration.ini"  
#### 3. Edit "configuration.ini" and replace <CHANGEME> with your Telegram's bot HTTP API token. 

#### Receiving a token and a chat for TelegramBot.
1. Open link http://t.me/BotFather to add BotFather to your Telegram.
2. Write command: /start
3. Write command: /newbot
4. Write bot’s name.
5. Write bot’s username (needs to have phrase “bot” in the end of the username).
6. Start chatting with your new bot by clicking the link provided by BotFather.
7. Copy the HTTP API token provided by BotFather.

## Entering a chat with the bot.
### Fleep

#### 1. Join the chat with the bot via the following link: https://fleep.io/chat/<The_Chat_ID_As_specified_in_conf> (live version chat can be found here: https://fleep.io/chat?cid=G0xzIA-BQq2iiADMqjZuZA )
#### 2. If needed, sign in / sign up to Fleep

### Telegram

#### 1. Sign in / Sign up to Telegram
#### 2. Search for @waldur_bot or open link at https://t.me/waldur_bot to skip the next step.
#### 3. Click on "waldur" and click "Start"

## Chatting with the bot.

### To chat with the bot, use "!" (exclamation mark) in front of the message you would like to send.

## Acquiring a token for the bot and asking about your projects.
### 1. Sign in with your account in [ETAIS](https://minu.etais.ee).  

### 2. Navigate to your profile management.  
![Navigation](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/wiki/images/token_1.PNG)  

### 3. Find your token by pressing 'eye' button and copy the token.  
![Acquiring token](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/wiki/images/token_2.PNG)

### 4. Give your token to the bot.  
![Giving token to bot](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/wiki/images/token_3.PNG)