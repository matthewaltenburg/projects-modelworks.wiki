## Approach 1: Using langchain built-in functionality

**Approach:** Used ConversationChain and ConversationSummaryMemory 

**Prompt 1:** { "query": "my name is sarah" }

**Response 1:** 

Hello! How can I assist you today?

It seems like your query is incomplete because it starts with "my name is sarah?" but the following line is empty. As a result, I don't have any information to proceed with or provide an answer to. Could you clarify what you're asking about?


**Prompt 2:**  {"query": "what is my name"}

**Response 2:**
Hello! It seems like your question was about asking for my name, but there are no additional details provided. Could you clarify or ask something else? Once you add more information, I can better assist you!

**CONCLUSION:** The approach doesn't consistently work. 