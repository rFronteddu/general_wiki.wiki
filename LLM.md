## Temperature
The temperature parameter controls how consistent are the model answers to the same prompt (more temperature brings in more randomness in the responses).


## Multi-turn prompts
* **LLM's are stateless**, they don't remember your previous interactions with them by default.
* You need to pass the LLM all prior prompts and responses to keep track of the conversation.

## Prompt Engineering
You can guide the model to improve its response for your task through specific instructions or by including different kinds of information:
* Providing examples of the task you are trying to carry out
* Specifying how to format responses
* Requesting that the model assume a particular "role or persona" when creating its response
* Including additional information or data for the model to use in its response