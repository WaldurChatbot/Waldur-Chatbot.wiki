1. The bot should respond to any input it receives. **[All use cases](../wiki/Use-cases)**
    1) If the bot doesn’t understand the input, it should ask for more simplified input. **[UC1](../wiki/Use-cases#uc-1), [UC18](../wiki/Use-cases#uc-18), [UC19](../wiki/Use-cases#uc-19)**
    2) If the bot understands the input, it should respond with correct information. **[All use cases](../wiki/Use-cases)**
    3) If the bot needs more information to find an answer, it should ask for more information. **[UC8](../wiki/Use-cases#uc-8), [UC9](../wiki/Use-cases#uc-9), [UC10](../wiki/Use-cases#uc-10), [UC11](../wiki/Use-cases#uc-11), [UC13](../wiki/Use-cases#uc-13), [UC16](../wiki/Use-cases#uc-16), [UC17](../wiki/Use-cases#uc-17), [UC18](../wiki/Use-cases#uc-18), [UC19](../wiki/Use-cases#uc-19), [UC21](../wiki/Use-cases#uc-21)**
    4) The bot should use a text recognition API to understand the input. **[All use cases](../wiki/Use-cases) but not [UC14](../wiki/Use-cases#uc-14)**
2. The bot should be able to send users data in the following ways:
    1) The data can be sent as a text message. **[All use cases](../wiki/Use-cases)**
    2) The data can be sent as a graph + accompanying text, if requested by the user. **[UC7](../wiki/Use-cases#uc-7)**  
3. The bot should be able to query the data from the Waldur REST API. **[All use cases](../wiki/Use-cases) but not [UC2](../wiki/Use-cases#uc-2), [UC14](../wiki/Use-cases#uc-14)**
4. The bot should be able to create graphs from queried data (if the graph is deemed helpful). **[UC7](../wiki/Use-cases#uc-7)**  
5. The bot should be able to create private cloud or virtual machine instances from user input. **[UC18](../wiki/Use-cases#uc-18), [UC19](../wiki/Use-cases#uc-19)**