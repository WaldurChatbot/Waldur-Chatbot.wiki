## UC1: Asking for information about global cloud service data.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.

**Actor:** Staff member

**Main scenario:**

1. The actor writes a message, asking “How many new organisations have registered this month?”
2. The bot answers with the number of the organisations that have been registered in this month.

**Alternative scenario:**

2. The bot does not understand the question and asks the actor: “Please simplify your question - I was unable to understand you!”
3. The actor then replies: “What’s the number of new organisations that were registered in this month?”
4. The bot replies with the requested number of organisations.

**Associated functional requirements:** 1, 1.i, 1.ii, 2.i

## UC2: Asking for information about monetisation and not giving enough details.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.

**Actor:** Staff member

**Main scenario:**

1. The actor asks the bot “Can you explain me where does the money go every month?”
2. The bot tries to query, but the input is too vague. The bot asks in turn “Please specify which project’s monetary situation would you like to know.”
3. The actor replies: “I would like to know more about <Project name>.”
4. The bot replies with the relevant data.

**Alternative scenario:**

4. The bot tries to query, but project specified by the actor does not exist. The bot asks for repeated input: “The requested project does not exist. Please specify another project!”
5. The actor replies: “Tell me about <Project 2 name>.”
6. The bot replies with the relevant data.

**Associated functional requirements:** 1, 1.ii, 1.iii, 2.i

## UC3: Owner asks about organisations he/she is part of.  

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.
  
**Actor:** Owner  

**Main scenario:**  

1. The actor asks the bot “Which organisations do I own?”  
2. The bot replies “You own a total of <no. of organisations> organisation(s). Here is the list of the organisations: <list of organisations>”. 

**Alternative scenario:**  

2. The bot replies “Can’t find any organisations associated with your account.”

**Associated functional requirements:** TODO

## UC4: Owner is asking about the services his/her project is currently using.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Owner  

**Main scenario:**  

1. The actor asks the bot “What kind of services is my project <Project name> using?”  
2. The bot replies “Your project <Project name> is using the following services: <list of services>.”  

**Alternative scenarios:**  

2.a. The bot replies “You are not part of “<Project name>” project.”  
2.b. The bot replies “<Project name> is not using any services.”

**Associated functional requirements:** TODO