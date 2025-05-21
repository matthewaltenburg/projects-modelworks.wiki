# 📝 Meeting Minutes

**Date:** May 14, 2025  
**Attendees:**  
- Xuan Liu  
- Tom Nguyen  
- Jana Ang  
- Jaylee Yuan  
- Scarlet Sun  
- Josh Patole  
- Arnav Kaher  

---

## 🗣️ Tutor & Stakeholder Feedback

### Feedback from Tutor
- Clarify delivery strategy and stakeholder coordination.
- Track JoeyLLM dependencies and define integration plans.
- Break down large PBIs into smaller sub-tasks.
- Use sprint reflection to guide next-semester planning.

### Feedback from Matthew
- Improve communication and feedback loop.
- Clarify feature priorities for the next sprint (web search, chat history).
- Matthew confirmed JoeyLLM may be hosted via **Ollama**.

---

## ✅ Current Sprint Status

- The core functionality is **nearing completion**.
- UI work using **React.js** is nearly done.
- Remaining tasks are focused on **UI refinements** and groundwork for upcoming features (e.g., chat history and web search).

---

## 🔜 Expectations for Next Sprint

- Implement **basic web search** functionality.  
- Add **simple chat history** (storage and retrieval).  
- Work already began this sprint, establishing a strong base for these features.

---

## 🚧 Deferred / Pending Tasks

- **API integration with JoeyLLM** is **not ready** and **not a current priority**.  
  - Will revisit in a future sprint.  
  - The team engaged the JoeyLLM team but got unclear responses, so escalated the query to **Matthew** directly.

---

## 🧩 Architecture and Integration Notes

- **Conversation templating** will likely follow formats from **Mistral** or **DeepSeek**, as noted by Matthew.
- Hosting and API strategy for **JoeyLLM**:
  - Under consideration: running a **JoeyLLM model via Ollama server container**.
  - *Matthew mentioned JoeyLLM may be hosted on Ollama in the future.*

---

## 💡 Library/Tooling Considerations

- Exploring use of the **Ollama `chat-history` library**, which is compatible with **JoeyLLM** when deployed via **Ollama**.
- Aligning the pipeline with this tooling ensures forward compatibility.

---

## ☁️ Cloud Integration Opportunities

- *Matthew noted the team may be eligible for up to **$10,000 in AWS cloud credits per person**.*  
  - Potential use for **cloud storage, compute resources**, and **scalable deployment**.
  - AWS integration should be explored for features like chat history persistence, LLM hosting, and web search indexing.

---

## 📌 Agenda Summary

### Focus for Current Session
- Finalize UI using **React.js**  
- Acknowledge that **chat history is needed** but can wait until next sprint  
- Review sprint backlog and prepare PBIs  

---

## 📦 Deliverables & Milestones

- **UI Milestones:**  
  - Complete React.js chat interface.  

- **System Orchestration:**  
  - Finalize container setup and optimize embedding model usage.  

- **Feature Backlog:**  
  - Refine PBIs for:
    - Chat History  
    - Role-based Prompts  
    - Retrieval-Augmented Generation (RAG)  

---

## 👥 Task Assignments

- **Jana and Xuan:**  
  - Continue working on React.js UI milestones.  

- **Scarlet and Jaylee:**  
  - Maintain Docker infrastructure and container setup.  

- **Arnav, Tom, and Josh:**  
  - Refine PBIs and prepare new feature tickets for Chat History, Role-based Prompts, and RAG.

---

## 🔄 Next Meeting / Sprint Preview

- **Next Meeting:** May 21, 2025  
- **Sprint 3 Presentation** and **Sprint Reflection** planned for Week 11

---

## ✅ Action Items (Due by Next Meeting)

- Delete any unused or dead branches.  
- Create tickets for all development tasks (e.g., LangChain Chat History).  
- Ensure UI is nearly finished — web search and chat history can be delivered in the next sprint.
