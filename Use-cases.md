## UC1: Asking for information about global cloud service data.

**Precondition(s):** ‘User’ is logged in and authorized. ‘User’ is using private chat with bot.

**Actor:** Staff member

**Main scenario:**

1. User writes a message, asking “How many new organizations have registered this month?”
2. The bot answers with the number of the organizations that have registered this month.

**Alternative scenario(s):**

2. The bot does not understand the question and asks the user: “Please simplify your question - I was unable to understand you!”
3. The user then replies: “What’s the number of new organisations that were registered this month?”
4. The bot replies with the requested number of organizations.

**Associated functional requirements:** 1, 1.i, 1.ii, 2.i

## UC2: Asking for information about monetization and not giving enough details.

**Precondition(s):** ‘User’ is logged in and authorized. ‘User’ is using private chat with bot.

**Actor:** Staff member

**Main scenario:**

1. The user asks the bot “Can you explain me where does the money go every month?”
2. The bot tries to query, but the input is too vague. The bot asks in turn “Please specify which project’s monetary situation would you like to know.”
3. The user replies: “I would like to know more about <Project name>.”
4. The bot replies with the relevant data.

**Alternative scenario(s):**

4. The bot tries to query, but project specified by the user does not exist. The bot asks for repeated input: “The requested project does not exist. Please specify another project!”
5. The user replies: “Tell me about <Project 2 name>.”
6. The bot replies with the relevant data.

**Associated functional requirements:** 1, 1.i, 1.ii, 1.iii, 2.i
