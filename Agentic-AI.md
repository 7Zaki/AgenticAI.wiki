### Definition
An Agent is a system that leverages an AI model to interact with its environment in order to achieve a user-defined objective. It combines reasoning, planning, and the execution of actions (often via external tools) to fulfill tasks.

Agent = AI Model (works as brain of Agent) + Capabilities and Tools (Body of Agent)

Lets understand about Brain of an AI agent i.e. AI Model
Brain is where all the thinking happens. The AI model handles reasoning and planning. It decides which Actions to take based on the situation.

The body represents everything the Agent is equipped to do.
The scope of possible actions depends on what the agent has been equipped with. For example, because humans lack wings, they can’t perform the “fly” Action, but they can execute Actions like “walk”, “run” ,“jump”, “grab”, and so on.

The most common AI model found in Agents is an LLM (Large Language Model), which takes Text as an input and outputs Text as well.
examples are GPT4 from OpenAI, LLama from Meta, Gemini from Google, etc. These models have been trained on a vast amount of text and are able to generalize well.
It's also possible to use models that accept other inputs as the Agent's core model. For example, a Vision Language Model (VLM), which is like an LLM but also understands images as input. 

But someone can ask, How ChatGPT can generate Images when it is just a text generating AI model ?
The answer lies in the additional functionality (called Tools) implemented by the developers of ChatGPT that it can use to generate images.

### What type of tasks can an Agent do?
An Agent can perform any task we implement via **Tools** to complete **Actions**.
The design of the Tools is very important and has a great impact on the quality of your Agent. Some tasks will require very specific Tools to be crafted, while others may be solved with general purpose tools like “web_search”.

_Note:_ _Actions are not the same as Tools. An Action, for instance, can involve the use of multiple Tools to complete._

To summarize, an Agent is a system that uses an AI Model (typically an LLM) as its core reasoning engine, to:

1. 1) **Understand natural language**: Interpret and respond to human instructions in a meaningful way.

1. 2) **Reason and plan**: Analyze information, make decisions, and devise strategies to solve problems.

1. 3) **Interact with its environment**: Gather information, take actions, and observe the results of those actions.