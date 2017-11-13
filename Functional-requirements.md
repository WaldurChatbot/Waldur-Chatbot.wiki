1. The bot should respond to any input it receives. **~[UC1](../wiki/Use-cases#uc1-asking-for-information-about-global-cloud-service-data), [UC2](../wiki/Use-cases#uc-2),~ [UC3](../wiki/Use-cases#uc-3), [UC4](../wiki/Use-cases#uc-4), [UC5](../wiki/Use-cases#uc-5)**
    1) If the bot doesn’t understand the input, it should ask for more simplified input. **~[UC1](../wiki/Use-cases#uc-1)~**
    2) If the bot understands the input, it should respond with correct information. **~[UC1](../wiki/Use-cases#uc-1), [UC2](../wiki/Use-cases#uc-2),~ [UC3](../wiki/Use-cases#uc-3), [UC4](../wiki/Use-cases#uc-4), [UC5](../wiki/Use-cases#uc-5)**
    3) If the bot needs more information to find an answer, it should ask for more information. **~[UC2](../wiki/Use-cases#uc-2)~**
    4) The bot should use a text recognition API to understand the input. **~[UC1](../wiki/Use-cases#uc-1), [UC2](../wiki/Use-cases#uc-2),~ [UC3](../wiki/Use-cases#uc-3), [UC4](../wiki/Use-cases#uc-4), [UC5](../wiki/Use-cases#uc-5)**
2. The bot should be able to send users data in the following ways:
    1) The data can be sent as a text message. **~[UC1](../wiki/Use-cases#uc-1), [UC2](../wiki/Use-cases#uc-2),~ [UC3](../wiki/Use-cases#uc-3), [UC4](../wiki/Use-cases#uc-4), [UC5](../wiki/Use-cases#uc-5)**
	2) The data can be sent as a graph + accompanying text, if requested by the user. 
3. The bot should be able to query the data from the Waldur REST API. **~[UC1](../wiki/Use-cases#uc-1), [UC2](../wiki/Use-cases#uc-2),~ [UC3](../wiki/Use-cases#uc-3), [UC4](../wiki/Use-cases#uc-4), [UC5](../wiki/Use-cases#uc-5)**
4. The bot should be able to create graphs from queried data (if the graph is deemed helpful).
5. The bot should be able to create private cloud or virtual machine instances from user input.