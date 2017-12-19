# Regular


## UC-1
### User authorisation.

**Preconditions:** Actor is logged in and unauthorised. Actor is in a private chat with bot. User’s token is missing, invalid or has expired.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor writes a message, asking about any implemented request.  
2. The bot answers: “Needed token to query Waldur API. Token was either invalid or missing. Please send token like this '?\<TOKEN>' or use the following url: \<URL>.”  
3. The actor provides the token by opening the URL and submitting the token in the form.  
4. The actor sends the request again.  
5. Bot answers according to the request.  

**Alternative scenarios:**  

a)  
* 2.The bot does not understand the request saying: “I am sorry, but I do not understand.”, and the scenario ends.  

b)  
* 3.The actor provides the token via chat by writing “?\<TOKEN>”.
* 4.The bot answers: “Thanks!”
* 5.The actor sends the request again.  
* 6.Bot answers according to the request.  

c)  
* 3.The actor does not provide the token.  
* 4.The actor sends the request again.  
* 5.Back to the second in the main scenario.  

d)  
* 3.The actor provides invalid token.  
* 4.The actor sends the request again.  
* 5.Back to the second in the main scenario.  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.i, 1.ii, 1.iv, 2.i, 3  
**Associated issue:** [#24](../issues/24)


## UC-2
### User is casually chatting with the chatbot.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.

**Actor:** Member of the organisation  

**Main scenario:**

1. The user writes something that's not a request: "Hi"
2. The bot responds with corresponding answer: "Hello"

**Alternative scenarios:**

2.  
    a) The bot does not understand the request saying: “I am sorry, but I do not understand.”  
    b) The bot thinks it was a request and answers: “Needed token to query Waldur API. Token was either invalid or missing. Please send token like this '?\<TOKEN>' or use the following url: \<URL>.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1.ii, 1.iv, 2.i  


# Information


## UC-3
### Owner asks about projects he/she is participating in.  

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.
  
**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “Please show me my current projects.”  
2. The bot replies: “You have \<no. of projects> projects in total.”  
3. The bot replies: “Organisation '\<org_name>':”  
4. The bot replies: “\<lists projects in organisation, each project on new line>.”  

Example reply:   
```
You have 3 projects in total.  
Organisation 'Waldur Chatbot testbed (LTAT.05.005)':  
    Waldur Chatbot testbed  
    2nd project  
Organisation 'Waldur Maie':  
    W-M project  
```
**Alternative scenarios:**  

2.  
    a) If the actor has only one project, the bot replies: “You have 1 project in total.” + 3. and 4.  
    b) If the actor has no project, the bot just replies: “You don't have any projects.”  
    c) If the bot does not understand the question, it just replies: “I am sorry, but I do not understand.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-projects-by-organisations)**  
**Associated issue: There is no issue for this currently. This request should be complete.**  


## UC-4
### Owner is asking about the providers his/her organisation is allowed to use.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “Please give me my service providers in organisation \<org_name>.”  
2. The bot replies: “You have access to \<no_of_services> service providers in \<org_name>.”  
3. The bot replies: “They are:”  
4. The bot replies: “\<list of available service providers, each provider on new line>”

Example reply:  
```
You have access to 5 service providers in Waldur Chatbot testbed (LTAT.05.005).
They are:
    WaldurChatbot
    NICPB HPC
    UT HPC (Public)
    Rocket (UT HPC)
    UT HPC (Campus)
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies: “I am sorry, but I do not understand.”  
    b) If only one service is in use: “You have access to 1 service provider in \<org_name>.\nThis service is \<s_name>.”  
    c) If the bot couldn’t find any names at all in user’s input, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    d) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<org_name>. Please check that an organisation with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-providers-in-organisation-x)**  
**Associated issue: [#53](../issues/53)**  


## UC-5
### Owner is asking about the virtual machines his organisation is currently using.  

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**   

1. The actor asks the bot: “Can you show me which virtual machines is my organisation \<org_name> using?”  
2. The bot replies: “You have \<no. of VMs> virtual machines in \<org_name>:
3. The bot replies: \<list of names and IP addresses, each virtual machine on new line>.”  

Example reply:  
```
You have 5 virtual machines in Waldur Chatbot testbed (LTAT.05.005):
    WaldurChatbot Production: 192.168.42.15 / 167.40.16.175
    Test321: 192.168.42.20 / 167.40.16.232
    WaldurChatbot Develop: 192.168.42.23 / 167.40.16.164
    Test123: 192.168.42.13 / -
    asdfg: 192.168.42.14 / 167.40.16.237
```

**Alternative scenarios:**  

2.  
    a) If the actor's organisation has only one virtual machine, the bot replies “You have 1 virtual machine in \<org_name>. The virtual machine is:\n    \<vm name and IP addresses>.”  
    b) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    c) If the user has no virtual machines, the bot replies: "You don't have any virtual machines in \<org_name>."  
    d) If the bot couldn’t find any names at all in user’s input, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<org_name>. Please check that an organisation with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-virtual-machines-in-organisation-x)**  
**Associated issue: [#43](../issues/43)**  


## UC-6
### User is asking about the organisations he/she is part of.   

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of _an organisation/multiple organisations_ 

**Main scenario:**   

1. The actor asks the bot “Please tell me what organisations am I part of.”  
2. The bot replies “You are part of <no. of organisations> organisations. They are:”  
3. The bot replies “\<list of organisations, each on new line>”

**Alternative scenarios:**  

2.  
    a) If the actor has only one project, the bot replies “You are part of 1 organisation. The organisation is \<name of organisation>.”  
    b) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
 
**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-organisations)**  
**Associated issue: There is no issue for this currently.**  


## UC-7
### Owner is asking about his organisation’s monthly costs.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Owner  

**Main scenario:**   

1. The actor asks the bot “Please tell me the monthly costs in my organisation \<organisation name>.”   
2. The bot sends a picture of a graph describing monthly costs in actor’s organisation.  

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”   
    b) If the bot couldn’t find any names at all in user’s input, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    c) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<org_name>. Please check that an organisation with that name exists.” 
 
**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 2.ii, 3, 4  
**[Associated request](../wiki/Requests#show-expenses-of-organisation-with-a-chart)**  
**Associated issue: [#9](../issues/9)**  


## UC-8
### List team members in organisation.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot “Who is working in my organisation \<org_name>?”  
2. The bot replies: “The following people are team members of \<org_name>:” 
3. The bot replies: “Owners:”
4. The bot replies: “\<list of "owner names: emails", each on new line>”
5. The bot replies: “Support:”
6. The bot replies: “\<list of "support personell names: emails", each on new line>”
7. The bot replies: “Others:”
8. The bot replies: “\<list of "type other names: emails", each on new line>”

Example reply:  
```
The following people are team members of Waldur Chatbot testbed (LTAT.05.005): 
Owners:
    Daniel Kütt: em@ail.com
    Märt Konsap: em@ail.com
    Alar Leemet: em@ail.com
    Silver Kirotar: em@ail.com
Other:
    Volodymyr Leno: em@ail.com
```
**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If there are no support/other personnel, the support/other part is left out.  
    c) If there exists only one owner and support:  

`“The following people are team members of  <org_name>:`  

`The owner:`

`<name of owner>: <email of owner>.`  

`The support:`

`<name of support person>: <email of support person>.`  

`Other:`

`<name of type other person>: <email of type other person>.”`  
    d) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-team-members-in-organisation-x)**  
**Associated issue: [#35](../issues/35)**  


## UC-9
### What happened in organisation.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot “What happened in my organisation \<org_name>?”  
2. The bot replies: 

`Here are the last <number_of_entries> audit log entries in  <org_name>:`
`<timestamp>`  
`Event: <event_type>`  
`<message>`  
`User: <associated_user_full_name> (if applicable)`  
`...`  

Example reply:
```
Here are the last 10 audit log entries in Waldur Chatbot testbed (LTAT.05.005): 
2017-12-08 19:25
Event: resource_creation_succeeded
Resource asdfg has been created.

...
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) The bot replies “Audit log in \<org_name> is empty.”  
    c) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    d) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  
    e) If audit log is empty: “Audit log in \<o_name> is empty.”  
    f) If audit log has 1 entry: “You have 1 audit log entry in \<o_name>: \<log that was already defined in main scenario>”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#what-happened-in-organisation-x)**  
**Associated issue: [#36](../issues/36)**  


## UC-10
### What happened in organisation’s project.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot “What happened in project \<p_name> of organisation \<org_name>?”  
2. The bot replies: 

`Here are the last <number_of_entries> audit log entries in project \<p_name> of organisation \<org_name>:`
`<timestamp>`  
`Event: <event_type>`  
`<message>`  
`User: <associated_user_full_name> (if applicable)`  
`...`  

Example reply:  
```
Here are the last 10 audit log entries in project Waldur Chatbot testbed of organisation Waldur Chatbot testbed (LTAT.05.005): 
2017-12-08 19:25
Event: resource_creation_succeeded
Resource asdfg has been created.

...
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) The bot replies “Nothing seems to have happened lately in organisation \<org_name>, project \<p_name>.”  
    c) If the bot couldn’t find an organisation name, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    d) If the bot couldn’t find a project in organisation, it replies: “Sorry, I wasn't able to find a project with the name \<p_name>. Please check that a project with that name exists.”  
    e) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's nor project's name in your request! Please write it out in capital case!”  
    f) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  
    g) If audit log is empty: “Audit log in project \<p_name> of organisation <o_name> is empty.”  
    h) If audit log has 1 entry: “You have 1 audit log entry in project \<p_name> of organisation <o_name>: \<log that was already defined in main scenario>”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#what-happened-in-project-x-organisation-y)**  
**Associated issue: [#41](../issues/41)**  


## UC-11
### List providers allowed to use in organisation’s project.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**   

1. The actor asks the bot: “Please give me my service providers in project \<p_name> of organisation \<org_name>.”  
2. The bot replies: “You have access to \<no_of_services> service providers in project \<p_name> of organisation \<org_name>.\nThey are:”  
3. The bot replies: “\<list of organisations, each on new line>”  

Example reply:  
```
You have access to 5 service providers in project Waldur Chatbot testbed of organisation Waldur Chatbot testbed (LTAT.05.005).
They are:
    UT HPC (Public)
    WaldurChatbot
    UT HPC (Campus)
    NICPB HPC
    Rocket (UT HPC)
```

**Alternative scenarios:**  

2. 
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If only one service provider is available: "You have access to 1 service provider in project \<p_name> of organisation \<org_name>. This service is \<s_name>."  
    c) If no service providers are available: "You don't have access to any service providers in project \<p_name> of organisation \<org_name>."  
    d) If the bot couldn’t find an organisation name, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a project in organisation, it replies: “Sorry, I wasn't able to find a project with the name \<p_name>. Please check that a project with that name exists.”  
    f) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's nor project's name in your request! Please write it out in capital case!”  
    g) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-providers-in-project-x-organisation-y)**  
**Associated issue: [#44](../issues/44)**  


## UC-12
### List all virtual machines available for user.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “What virtual machines do I have?”  
2. The bot replies “You have \<no. of vms> virtual machines in total.”  
3. The bot replies “Organisation '\<org_name>':”  
4. The bot replies “\<lists vms and their public IPs in organisation, each vm on new line>.”  

Example reply:   
```
You have 3 virtual machines in total.
Organisation 'Waldur Chatbot testbed (LTAT.05.005)':
    WaldurChatbot Develop: 111.11.11.111 / -
    WaldurChatbot Production: 111.11.11.112 / -
Organisation 'Waldur Maie':
    Waldur Maie machine: - / -
```
 
**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If the user has only one vm: "You have 1 virtual machine in total." + 3. and 4. 
    c) If the user has no virtual machines, the bot replies: "You don't have any virtual machines."  
    d) If a vm has no public IP, "-" is displayed on the IP location.
 
**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-all-virtual-machines)**  
**Associated issue: [#58](../issues/58)**  


## UC-13
### List virtual machines available for user in organisation’s project.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “What virtual machines do I have in project \<p_name> of organisation \<org_name>?”  
2. The bot replies: “You have \<no_of_vms> virtual machines in project \<p_name> of organisation \<org_name>.”  
3. The bot replies: “\<list of vms and their respective IPs>.”  

Example reply:
```
You have 5 virtual machines in project Waldur Chatbot testbed of organisation Waldur Chatbot testbed (LTAT.05.005):
    WaldurChatbot Production: 192.168.42.15 / 111.11.11.111
    Test123: 192.168.42.13 / -
    asdfg: 192.168.42.14 / 111.11.11.112
    Test321: 192.168.42.20 / 111.11.11.113
    WaldurChatbot Develop: 192.168.42.23 / 111.11.11.114
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If the user has only one vm: "You have 1 virtual machine in project \<p_name> of organisation \<org_name>. The virtual machine is:\n    \<vm name and IPs>."  
    c) If the user has no virtual machines, the bot replies: "You don't have any virtual machines in project \<p_name> of organisation \<org_name>."  
    d) If the bot couldn’t find an organisation name, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a project in organisation, it replies: “Sorry, I wasn't able to find a project with the name \<p_name>. Please check that a project with that name exists.”  
    f) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's nor project's name in your request! Please write it out in capital case!”  
    g) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-virtual-machines-in-project-x-organisation-y)**  
**Associated issue: [#45](../issues/45)**  


## UC-14
### Help.

**Preconditions:** Actor is logged. Actor is in a chat with bot.  

**Actor:** Any user  

**Main scenario:**  

1. The actor writes to the bot “Help”.  
2. The bot replies with information defined in help.  

**Alternative scenarios:**  

2. If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i  
**[Associated request](../wiki/Requests#help)**  
**Associated issue: [#42](../issues/42)**  


## UC-15
### List private clouds.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “Please give me my private clouds.”  
2. The bot replies: “You have \<no_of_private_clouds> private clouds in total. \<org_name>':”  
3. The bot replies: “\<list_of_users_private_clouds>.”  

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If the user has only one private cloud: “You have 1 private cloud. Organisation '\<org_name>':” + 3.  
    c) If the user has no private clouds, the bot replies: “You don't have any private clouds.”  
 
**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-private-clouds)**  
**Associated issue: [#46](../issues/46)**  


## UC-16
### List private clouds in organisation.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot: “Please give me my private clouds in \<org_name>.”  
2. The bot replies: “You have \<no_of_private_clouds> private clouds in \<org_name>.\n    They are  \<list_of_private_clouds>.”  

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If the user has only one private cloud: “You have 1 private cloud in \<org_name>.\nIt’s name is \<name_of_private_cloud>.”  
    c) If the user has no private clouds, the bot replies: “You don't have any private clouds in \<org_name>.”  
    d) If the bot couldn’t find any names at all in user’s input, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<org_name>. Please check that an organisation with that name exists.”  

Example reply:
```
You have 1 private cloud in Waldur Chatbot testbed (LTAT.05.005).
It's name is WaldurChatbot.
```

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-private-clouds-in-organisation-x)**  
**Associated issue: [#47](../issues/47)**  


## UC-17
### List private clouds in organisation’s project.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**   

1. The actor asks the bot “Could you please list all my private clouds in project \<p_name> of organisation \<org_name>?” 
2. The bot replies “You have \<no of private clouds> in project \<p_name> of organisation \<org_name>.\nThey are:”  
3. The bot replies “\<list of private clouds, each cloud on new line>”  

**Alternative scenarios:**  

2.  
    a) If the user has no private clouds, the bot replies “You don't have any private clouds in project \<p_name> of organisation \<org_name>.”  
    b) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    c) If the user has only one private cloud: “You have 1 private cloud in project \<p_name> of organisation \<org_name>.\nIt’s name is \<name_of_private_cloud>.”  
    d) If the bot couldn’t find an organisation name, it replies: “Sorry, I wasn't able to find an organisation's name in your request! Please write it out in capital case!”  
    e) If the bot couldn’t find a project in organisation, it replies: “Sorry, I wasn't able to find a project with the name \<p_name>. Please check that a project with that name exists.”  
    f) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find an organisation's nor project's name in your request! Please write it out in capital case!”  
    g) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find an organisation with the name \<organisation_name>. Please check that an organisation with that name exists.”  

Example reply:
```
You have 1 private cloud in project Waldur Chatbot testbed of organisation Waldur Chatbot testbed (LTAT.05.005).
It's name is WaldurChatbot.
```

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#list-private-clouds-in-project-x-organisation-y)**  
**Associated issue: [#48](../issues/48)**   


## UC-20
### What happened in project.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot “What happened in my project \<p_name>?”  
2. The bot replies: 

`Here are the last <number_of_entries> audit log entries in  <p_name>:`
`<timestamp>`  
`Event: <event_type>`  
`<message>`  
`User: <associated_user_full_name> (if applicable)`  
`...`  

Example reply:
```
Here are the last 10 audit log entries in project Waldur Chatbot testbed: 
2017-12-08 19:25
Event: resource_creation_succeeded
Resource asdfg has been created.

...
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) The bot replies “Audit log in \<p_name> is empty.”  
    c) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find a project's name in your request! Please write it out in capital case!”  
    d) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find a project with the name \<p_name>. Please check that a project with that name exists.”  
    e) If audit log is empty: “Audit log in \<p_name> is empty.”  
    f) If audit log has 1 entry: “You have 1 audit log entry in \<p_name>: \<log that was already defined in main scenario>”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#what-happened-in-project-x)**  
**Associated issue: [#41](../issues/41)**  


## UC-21
### Information about a virtual machine.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot.  

**Actor:** Member of the organisation  

**Main scenario:**  

1. The actor asks the bot “What's the state of virtual machine \<v_name>?”  
2. The bot replies:  
`Current information about virtual machine \<v_name>:`
`Organisation: \<o_name>`  
`Project: \<p_name>`  
`Provider: \<provider_name>`  
`Internal IP(s): \<internal ip addresses>`  
`External IP(s): \<external ip addresses>`  
`Security groups: \<security groups>`  
`Status: \<status>`  

Example reply:
```
Current information about virtual machine WonderMachine:
    Organisation: Waldur Maie
    Project: W-M project
    Provider: ThisIsAWmVm
    Internal IP(s): 192.168.42.24
    External IP(s): -
    Security groups: ssh, default
    Status: OK
```

**Alternative scenarios:**  

2.  
    a) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
    b) If the bot couldn’t find any names at all, it replies: “Sorry, I wasn't able to find a virtual machine’s name in your request! Please write it out in capital case!”  
    c) If the bot couldn’t find a relevant name, it replies: “Sorry, I wasn't able to find a virtual machine with the name “\<v_name>”. Please check that a virtual machine with that name exists.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.ii, 1.iii, 1.iv, 2.i, 3  
**[Associated request](../wiki/Requests#information-about-virtual-machine)**  
**Associated issue: [#71](../issues/71)** 


# Actions


## UC-18
### Create a VPC. - TODO along with implementation

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot. Actor has privileges for creating instances.  

**Actor:** System administrator or project manager (can be regular member in organisation)  

**Main scenario:**  

1. The actor writes to the bot to create a VPC, providing it with information.  
2. The bot creates a VPC and replies with relevant data.  

**Alternative scenarios:**  

2.  
    a) The bot replies “VPC was not created.”  
    b) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  
 
**Implemented:** No.  
**Associated functional requirements:** 1, 1.i, 1.ii, 1.iii, 1.iv, 2.i, 3, 5  
**[Associated request](../wiki/Requests#create-a-vpc-from-provider-x-in-project-y-organisation-y)**  
**Associated issue: [#49](../issues/49)**  


## UC-19
### Create a virtual machine.

**Preconditions:** Actor is logged in and authorised. Actor is in a private chat with bot. Actor has privileges for creating instances.  
  
**Actor:** System administrator or project manager (can be regular member in organisation)  

**Main scenario:**  

1. The actor writes to the bot to create a virtual machine, providing it with information. Example: “Please create a vm.” for starting.  
2. The bot creates a virtual machine and replies with relevant data.  

**Alternative scenarios:**  

2.  
    a) If actor provides incorrect data or cancel the creation, the bot replies “Not creating vm.”  
    b) If the bot does not understand the question, it replies “I am sorry, but I do not understand.”  

**Implemented:** Yes.  
**Associated functional requirements:** 1, 1.i, 1.ii, 1.iii, 1.iv, 2.i, 3, 5  
**[Associated request](../wiki/Requests#create-a-virtual-machine)**  
**Associated issue: [#27](../issues/27)**  