\# Tool Calling Demo



A minimal Python demo showing how LLM tool calling works using the Groq API.



\## What is a Tool Call?



A tool call is when a language model decides it needs to run an external

function to answer a question, instead of guessing from its training data.



The flow:

1\. You send a user message + a list of available tools (with JSON schemas)

2\. The model replies with the function name + arguments it wants to call

3\. Your code runs the actual function and sends the result back

4\. The model uses that result to write its final natural-language answer



\## Project Structure



tool-calling-demo/

├── main.py        # main script

├── .env           # your API key (never committed)

├── .gitignore

└── README.md



\## Setup



1\. Create and activate a virtual environment:

&#x20;  python -m venv venv

&#x20;  venv\\Scripts\\activate



2\. Install dependencies:

&#x20;  pip install groq python-dotenv



3\. Create a .env file with your Groq API key:

&#x20;  GROQ\_API\_KEY=your\_key\_here



\## Run



&#x20;  python main.py



\## Expected Output



&#x20;  Tool name: lookup\_order\_status

&#x20;  Arguments: {"order\_id": "A123"}



&#x20;  FINAL ANSWER: Your order A123 has been shipped.

&#x20;  Expected arrival: December 10, 2026.

