# Meeting Minutes

**Date:** May 7, 2025

**Attendees:**  
- Xuan Liu  
- Tom Nguyen  
- Jana Ang  
- Jaylee Yuan  
- Scarlet Sun  
- Josh Patole  
- Arnav Kaher  

---

## Agenda

### Focus for Current Session
- Self-led work; ensure the UI and all modules are up and running  
- Container deployment update: the embedding model is causing image size bloating, but it's safe to continue  
- New feature from Matthew: adding an issue automatically updates our project board  
- **General GitHub housekeeping:**  
  - Protect the `main` branch  
  - Clean up any dead branches  
- **Discord:**  
  - Post an update in the hub channel (include today’s date in the title)  
  - Use JoeyLLM’s hub as a reference  

---

## Discussion

### Tutor Feedback & Adjusted Strategy
- **Sprint with Elena:**  
  - Avoid over‑investing time in any single component (e.g., getting React fully polished)  
  - Map every piece of work to a ticket  
  - Document each decision‑making process in the issue description  
  - Ensure that opening an issue provides a clear summary of what was tried, the decision taken, and next steps  

---

### Decision-making table for React.js:<dr>
Legend: + = strength/easy/high, ~ = moderate, – = weakness/difficult/low.
| UI \ Criteria            | Flexibility | Containerizability | Learning Curve | Dev Speed | Community Support | Performance | Real‑time Capabilities | Final Score |
|--------------------------|:-----------:|:------------------:|:--------------:|:---------:|:-----------------:|:-----------:|:----------------------:|:-----------:|
| **Gradio UI**            |     +       |         -          |       +        |     +     |        +          |     ~       |           ~            |     3       |
| **OpenWeb UI**           |     -       |         -          |       ~        |     +     |        ~          |     +       |           +            |     1      |
| **React.JS UI**          |     +       |         +          |       –        |     ~     |        +          |     +       |           +            |      4      |

---

## Deliverables & Milestones
- **UI Milestones:**  
  - Integrate React.JS components for chat interface  
- **Orchestration Tasks:**  
  - Finalize container setup (embedding model optimization)  
- **PBI Refinement:**  
  - Chat history feature  

---

## Assignment of Tasks

- **Jana and Xuan:**  
  - Work on UI Milestones (move on to React.JS)  
- **Scarlet and Jaylee:**  
  - Focus on Orchestration tasks  
- **Arnav, Tom, and Josh:**  
  - Refine PBIs  
  - Add additional functionality (Chat History, Role‑based Prompts, Retrieval‑Augmented Generation [RAG])  

---

## Next Meeting / Sprint Preview
- **Next Meeting:** May 14, 2025  
- **Week 11 Preview:**  
  - Optimize embedding model within the container  
  - Deepen issue documentation and decision tracking
  - Implementation of UI using React
  - Sprint reflection

---

## Action Items (Due by Next Meeting)
- Identify and delete any dead branches  
- Document decision processes in each new issue (e.g., React vs. Gradio vs. openWeb UI comparison)  
- Create tickets for every development step (e.g., Langchain Chat History)  
- Evaluate and recommend a backend stack (FastAPI vs. async Flask; include Postman setup)  


