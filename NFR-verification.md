### [[Non functional requirements]]

1. The product is already published under MIT license: https://github.com/WaldurChatbot/Waldur-Chatbot/blob/master/LICENSE
2. The longest time we have had to wait is less than 10 seconds. Otherwise this can take longer only if the bot hasn't been deployed, or is still in deployment. Also there's a chance that the bot crashes unexpectedly - in this case, the bot might not answer at all! :)
3. This requirement is partly satisfied. Some responses in create_vm and the response received after submitting a token via chat are faster or instantaneous. All other requests are answered in about 1,5-5 seconds.  We consider this requirement satisfied.
4. As we don’t have access to staff privileges, we instead can replace it with other members of the team, who do not have access to create virtual machines [UC-19](../wiki/use-cases#uc-19), but owners do have.
5. Implemented, as all the request that require the user to be authenticated, ask for a token.
6. Not implemented - chat dependent implementation.
7. This requirement is met, as the main bot logic in Waldur Chatbot only determines the best response to the requests received from chat client interfaces. Additional chat interfaces can be added or removed when needed. This project initially tried to create Fleep interface too, but as this proved to be difficult because of poor documentation and a faulty API, further development discontinued.
