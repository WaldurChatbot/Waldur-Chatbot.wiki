1. The bot should answer in complete sentences.
2. The bot should recognise the English language
3. The product should be open-source and published under MIT license.
4. The bot should reply under 30 seconds to users’ queries. 
5. Talking to the bot should feel like talking to a person (the bot should not reply instantly, 1-2 second delay between responses).  
6. There are 2 kinds of users
    1) Owners - clients, who are using the cloud platform. They can query about the platforms they are authorised to.
    2) Staff - managers of the cloud platform service, they can query about general usage, but also owner specific information.
7. The users have to authenticate themselves before being able to query information from the bot.
8. The owners should have access only to data from the cloud platforms they are authorized to.
9. The staff should have no restrictions in accessing data in the cloud.
10. If a conversation has multiple participants and a user queries data that at least one of them is unauthorized to query themselves, the user querying should be asked for a confirmation.
11. The main bot logic should be a separate complete package that can be easily integrated with Fleep (and later with Slack + Rocketchat)
