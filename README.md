A **LangChain**-based hybrid memory system that records meetings using three
memory types: buffer, summary, and entity memory.

## Tech Stack

- **Framework:** [LangChain](https://python.langchain.com/)
- **LLM:** OpenAI `gpt-4o-mini`
- **Notebook:** Jupyter / Python 3.12
- **Token counting:** `tiktoken`

## What it does

Addresses the problem of managing complex meetings that involves multiple tasks such as standups, planning sessions, summarization key discussions, tracking decisions and follow ups on action items. 

Long transcript evolve over time leading to difficulty tracing back decisions in original conversation and action items can be missed. 

Bot acts as a sort of companion reliable to meet the requirements of an assistance during the meeting, performing: 
- Retain the full meeting transcript for detailed review 
- Generate concise summaries for sharing with stakeholders
- Extract structured information such as goals, decisions, action items, and deadlines  
