1. The product should be open-source and published under MIT license.
2. The bot should reply under 30 seconds to users’ queries. 
3. Talking to the bot should feel like talking to a person (the bot should not reply instantly, 1-2 second delay between responses).  
4. There are 2 kinds of users
    1) Owners - clients, who are using the cloud platform. They can query about the platforms they are authorised to.
    2) Staff - managers of the cloud platform service, they can query about general usage, but also owner specific information.
5. The users have to authenticate themselves before being able to query information from the bot.
6. The owners should have access only to data from the cloud platforms they are authorized to.
7. The staff should have no restrictions in accessing data in the cloud.
8. If a conversation has multiple participants and a user queries data that at least one of them is unauthorized to query themselves, the user querying should be asked for a confirmation.
9. The main bot logic should be a separate complete package that can be easily integrated with Fleep (and later with Slack + Rocketchat)
