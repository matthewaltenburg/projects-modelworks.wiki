# Meeting Minutes

**Date:** April 16, 2025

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

- Review of current container strategy (Ollama & logic separation)  
- Stand Up updates (TurboScribe transcript, Docker integration, and pipeline status)  
- Meeting with other interested stakeholders on discord 
- Sprint discussion and feedback from Sprint 1  
- Docker Hub / Dockerfile updates  

---

## Discussion

### Community Updates

- **Community Input:**  
  - Stu Robson will help gather data (volunteers may be needed).  
  - George Jacob provided additional context.

### Architectural Updates

- **Containers & Logic Flow:**  
  - Two containers are active: one for Ollama, one for the remaining logic.  
  - Over the next two months, aim to have JoeyLLM operational and integrated.  
  - **Flow:** Run JoeyLLM → if the confidence is low, redirect to Ollama → if still low, revert to Open AI's API.

### Stand Up and Tooling Updates

- **General Updates:**  
  - TurboScribe transcript captured by Jaylee.  
  - Dockerfile is available in its branch, and although the pipeline is built, stability must be ensured.
  - Using langchain with an initial 1-billion-parameter container, with plans to upgrade to 27-billion.

- **Docker & Dependency Migration:**  
  - Tom is overseeing the gradual transfer of dependencies into the Dockerfile, following a one-item-at-a-time approach.

- **Tooling Changes:**  
  - Transitioning from Deepseek to Gemma3 ([Gemma3 on Ollama](https://ollama.com/library/gemma3)).  
  - Moving from Gradio to OpenWeb UI.
  - Exploring additional containers for the database and logic segmentation.

### Discord Dev Sync and JoeyLLM Collaboration

- **Collaboration Overview:**  
  - The JoeyLLM and Modelworks teams will have joint meetings focusing on frontend, website logic, and overall system API integration.
  
- **Key Discussion Points:**  
  - Define system use cases (e.g., creating an API that supports multiple AI models).  
  - Consider Kubernetes and workflow tools like AirFlow for project scalability.
  - JoeyLLM training is underway, with scaling efforts expected to yield better performance.
  - Progress on a Tiny GPT model is being tracked, and Milad Ketabi may join for additional scaling support.

### Sprint Discussion & Feedback

- **Feedback Highlights:**  
  - Emphasize *tangible* deliverables instead of routine tasks - need something concrete.
  - Clearly define “product” outputs for effective stakeholder engagement.
  - Break down tasks efficiently, addressing uncertainties quickly.

---

## Next Meeting / Sprint Preview

**Agenda:**

- Review Dockerfile integration and Docker Hub status  
- Update on UI development and container segmentation  
- Status of JoeyLLM training pipeline and API confidence logic  
- Coordination with the JoeyLLM team and review of action items

---

## Action Items (Due by Next Meeting)

- **Development Team:**
  - Implement Dockerfile & Docker Hub
  - Outline strategies for splitting the application into dedicated containers.
  - Develop a Docker Compose script for managing multiple containers.

- **Documentation & Infrastructure Team:**
  - Convert meeting expectations and sprint goals into actionable Docker Hub issues.
  - Establish clear communication with the JoeyLLM team regarding API requirements.