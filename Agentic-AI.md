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

1. **Understand natural language**: Interpret and respond to human instructions in a meaningful way.

1. **Reason and plan**: Analyze information, make decisions, and devise strategies to solve problems.

1. **Interact with its environment**: Gather information, take actions, and observe the results of those actions.


### LLMs
An LLM is a type of AI model that excels at understanding and generating human language. They are trained on vast amounts of text data, allowing them to learn patterns, structure, and even nuance in language. These models typically consist of many millions of parameters.

Most LLMs nowadays are built on the Transformer architecture—a deep learning architecture based on the “Attention” algorithm, that has gained significant interest since the release of BERT from Google in 2018.

There are 3 types of transformers:
1. **Encoders**
An encoder-based Transformer takes text (or other data) as input and outputs a dense representation (or embedding) of that text. Example: BERT from Google
Use Cases: Text classification, semantic search, Named Entity Recognition
Typical Size: Millions of parameters

2. **Decoders**
A decoder-based Transformer focuses on generating new tokens to complete a sequence, one token at a time. Example: Llama from Meta
Use Cases: Text generation, chatbots, code generation
Typical Size: Billions (in the US sense, i.e., 10^9) of parameters

3. **Seq2Seq (Encoder–Decoder)**
A sequence-to-sequence Transformer combines an encoder and a decoder. The encoder first processes the input sequence into a context representation, then the decoder generates an output sequence. Example: T5, BART
Use Cases: Translation, Summarization, Paraphrasing
Typical Size: Millions of parameters

Although Large Language Models come in various forms, LLMs are typically decoder-based models with billions of parameters.

The underlying principle of an LLM is simple yet highly effective: its objective is to predict the next token, given a sequence of previous tokens. A “token” is the unit of information an LLM works with. You can think of a “token” as if it was a “word”, but for efficiency reasons LLMs don’t use whole words.
For example, while English has an estimated 600,000 words, an LLM might have a vocabulary of around 32,000 tokens (as is the case with Llama 2). Tokenization often works on sub-word units that can be combined.
For instance, consider how the tokens “interest” and “ing” can be combined to form “interesting”, or “ed” can be appended to form “interested.”

### Now coming back to agents

Agents work in a continuous cycle of: thinking (Thought) → acting (Act) and observing (Observe).
Let’s break down these actions together:
1. **Thought:** The LLM part of the Agent decides what the next step should be.
1. **Action:** The agent takes an action, by calling the tools with the associated arguments.
1. **Observation:** The model reflects on the response from the tool.

In many Agent frameworks, the rules and guidelines are embedded directly into the system prompt, ensuring that every cycle adheres to a defined logic.
In a simplified version, our system prompt may look like this:
<img width="417" alt="agent_screenshot" src="https://github.com/user-attachments/assets/14b19918-b7a7-4534-b0d2-3a6672d68430" />

We see here that in the System Message we defined :
1. The Agent’s behavior.
1. The Tools our Agent has access to,
1. The Thought-Action-Observation Cycle, that we bake into the LLM instructions.


### Thought: Internal Reasoning and the ReAct Approach
Thoughts represent the Agent’s internal reasoning and planning processes to solve the task.
This utilises the agent’s Large Language Model (LLM) capacity to analyze information when presented in its prompt.
Think of it as the agent’s internal dialogue, where it considers the task at hand and strategizes its approach.
The Agent’s thoughts are responsible for accessing current observations and decide what the next action(s) should be.
Through this process, the agent can break down complex problems into smaller, more manageable steps, reflect on past experiences, and continuously adjust its plans based on new information.

Here are some examples of common thoughts:
1. Type of Thought: **Planning**    
   Example- “I need to break this task into three steps: 1) gather data, 2) analyze trends, 3) generate report”

1. Type of Thought: **Decision Making**    
   Example- “Given the user’s budget constraints, I should recommend the mid-tier option”

1. Type of Thought: **Memory Integration**    
   Example- “The user mentioned their preference for Python earlier, so I’ll provide examples in Python”

1. Type of Thought: **Prioritization**    
   Example- “The security vulnerability should be addressed before adding new features”

A key method is the ReAct approach, which is the concatenation of “Reasoning” (Think) with “Acting” (Act).
ReAct is a simple prompting technique that appends “Let’s think step by step” before letting the LLM decode the next tokens.

Indeed, prompting the model to think “step by step” encourages the decoding process toward next tokens that generate a plan, rather than a final solution, since the model is encouraged to decompose the problem into sub-tasks.

This allows the model to consider sub-steps in more detail, which in general leads to less errors than trying to generate the final solution directly.


### Actions: Enabling the Agent to Engage with Its Environment
Actions are the concrete steps an AI agent takes to interact with its environment. Whether it’s browsing the web for information or controlling a physical device, each action is a deliberate operation executed by the agent. For example, an agent assisting with customer service might retrieve customer data, offer support articles, or transfer issues to a human representative.

Actions themselves can serve many purposes:
1. Type of Action: **Information Gathering**    
   Description- “Performing web searches, querying databases, or retrieving documents.”

1. Type of Action: **Environment Interaction**    
   Example- “Manipulating digital interfaces or controlling physical devices.”

1. Type of Action: **Communication**    
   Example- “Engaging with users via chat or collaborating with other agents.”

### Observe: Integrating Feedback to Reflect and Adapt
Observations are how an Agent perceives the consequences of its actions. They provide crucial information that fuels the Agent’s thought process and guides future actions. They are signals from the environment—whether it’s data from an API, error messages, or system logs—that guide the next cycle of thought.
In the observation phase, the agent:
1. **Collects Feedback:** Receives data or confirmation that its action was successful (or not).
1. **Appends Results:** Integrates the new information into its existing context, effectively updating its memory.
1. **Adapts its Strategy:** Uses this updated context to refine subsequent thoughts and actions.

This iterative incorporation of feedback ensures the agent remains dynamically aligned with its goals, constantly learning and adjusting based on real-world outcomes.

These observations can take many forms, 
1. Type of Observation: **System Feedback**    
   Example- “Error messages, success notifications, status codes”

1. Type of Observation: **Environmental Data**    
   Example- “Sensor readings, system metrics, resource usage”

1. Type of Observation: **Time-based Events**    
   Example- “Deadlines reached, scheduled tasks completed”

