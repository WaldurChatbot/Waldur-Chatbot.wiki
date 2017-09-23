1. The bot should respond to any input the bot receives.
    1) If the bot doesn’t understand the input, should ask for repeated input.
    2) If the bot understands, should respond with correct info.
    3) If the bot needs more information to find an answer, the bot should ask for more information.
2. The bot should be able to send users data in different ways, depending on question:
    1) The data should be sent in the response sentence if feasible.
    2) The data should be sent as a graph (a pic of it) if requested
3. There are 2 kinds of user
    1) Owners - clients, who are using the cloud platform. The can query about their platform usage etc.
    2) Staff - managers of the cloud platform service, they can query about general usage, but also owner specific info (like in 3.i)
4. The users have to authenticate themselves before being able to query information from the bot.
5. The bot should be able to query the data from the Waldur REST API
6. The main bot logic should be a separate complete package that can be easily integrated with any chat platform.

**WIP**
