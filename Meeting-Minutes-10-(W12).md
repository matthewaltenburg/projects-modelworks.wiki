# 📝 Meeting Minutes

**Date:** 14th May, 2025  
**Attendees:** All present

---

## ✅ Current Sprint Status

- The core functionality is **nearing completion**.
- Remaining work is primarily focused on **UI improvements and refinements**.

---

## 🔜 Expectations for Next Sprint

- Implement **basic web search** functionality  
- Add **simple chat history** (storage and retrieval)  
- We already started laying the groundwork for these features in the current sprint, setting a strong foundation for deployment in the next sprint.

---

## 🚧 Deferred / Pending Tasks

- **API integration with JoeyLLM** is **not ready yet** and **not a current priority**.  
  - Will revisit in a later sprint.  
  - We reached out to the JoeyLLM team, but received uncertain responses, so we escalated the query to **Matthew** directly.

---

## 🧩 Architecture and Integration Notes

- **Conversation templating** will likely follow the structure of **Mistral** or **DeepSeek** (as suggested by Matthew).
- **API calling to JoeyLLM**:
  - Still under consideration.
  - One potential approach is to host the model using **Ollama**, which would involve running an **Ollama server container** for LLM calls.  
  - *Matthew mentioned that JoeyLLM might eventually be hosted on Ollama.*

---

## 💡 Library/Tooling Considerations

- The team is exploring the use of the **Ollama `chat-history` library** in the pipeline.  
  - This library aligns with the planned deployment of **JoeyLLM** via **Ollama**, enabling smooth integration and forward compatibility.

---

## ☁️ Cloud Integration Opportunities

- *Matthew shared that we may be eligible for up to **$10,000 in AWS cloud credits per person**.*  
  - This opens the possibility of leveraging **AWS for cloud storage, compute, and scalable deployment** as the project grows.  
  - We should explore AWS integration in upcoming sprints to support features like chat history persistence, web search indexing, and future LLM hosting.
