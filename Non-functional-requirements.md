1. The product should be open-source and published under MIT license.
2. The bot should reply under 30 seconds to users’ queries. 
3. Talking to the bot should feel like talking to a person (the bot should not reply instantly, 1-2 second delay between responses).  
4. There are 3 kinds of users
    1) Owners - clients, who are using the cloud platform. They can query only about the platforms they are authorised to.
    2) ~Staff - managers / administrators of the cloud platform service, they can query about general usage, but also owner specific information. Restrictions of owners do not apply.~
    3) Other members in organisation - more restrictions than for owners. 
5. The users have to authenticate themselves before being able to query information from the bot.
6. ~If a conversation has multiple participants and a user queries data that at least one of them is unauthorized to query themselves, the user querying should be asked for a confirmation.~
7. The main bot logic should be a separate complete package that can be easily integrated with Fleep (and later with Slack + Rocketchat)
