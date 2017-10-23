
1. The bot should respond to any input it receives. **[UC1](../wiki/Use-cases), [UC2](../Use-cases), [UC3](../Use-cases#uc3-owner-asks-about-organisations-heshe-is-part-of), [UC4](../Use-cases)**
    1) If the bot doesn’t understand the input, it should ask for more simplified input. **[UC1](../Use-cases)**
    2) If the bot understands the input, it should respond with correct information. **[UC1](../Use-cases), [UC2](../Use-case), [UC3](../Use-cases), [UC4](../Use-cases)**
    3) If the bot needs more information to find an answer, it should ask for more information. **[UC2](../Use-cases)**
    4) The bot should use a text recognition API to understand the input. **[UC1](../Use-cases), [UC2](../Use-cases), [UC3](../Use-cases), [UC4](../Use-cases)**
2. The bot should be able to send users data in the following ways:
    1) The data can be sent as a text message. **[UC1](../Use-cases), [UC2](../Use-cases), [UC3](../Use-cases), [UC4](../Use-cases)**
    2) The data can be sent as a graph + accompanying text, if requested by the user. 
3. The bot should be able to query the data from the Waldur REST API. **[UC1](../Use-cases), [UC2](../Use-cases), [UC3](../Use-cases), [UC4](../Use-cases)**
4. The bot should be able to create graphs from queried data (if the graph is deemed helpful).