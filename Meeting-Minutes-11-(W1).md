# Meeting Minutes

**Date:** July 25, 2025  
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

### Project Setup & Infrastructure
- Kickoff meeting and project expectations
- Backend–Frontend integration (JoeyLLM API)
- Development environment setup
- Tooling and coordination

---

## Discussion

### Supervisor Guidance (Matthew @ 8:30am, 10:00am)
- **Progress Communication:**  
  - Create a **template** for reporting roadblocks and mistakes.
  - Record and report to Matthew and Andy, CC tutor. Include:
    - What worked
    - What didn’t work
    - Mistakes / roadblocks
- **JoeyLLM Integration:**  
  - Today's goal: **hook backend with frontend**  
  - Target layout: **Claude.ai-like UI** (photo needed)
  - JoeyLLM currently handles **up to 10 concurrent users**
- **Current Direction:**  
  - Don't worry about things not working perfectly.  
  - ChatGPT and Claude can be used for development support.
  - Andy and Matthew welcome **constructive disagreements**.
  - The focus is **learning**, not perfect documentation.

---

### Tech Instructions
- Go to the **Modelworks GitHub repo**, download `main.py`
- Use **WSL**:
  - Set up a Python environment (`python -m venv venv`)
  - Activate it (`source venv/bin/activate`)
  - Run `pip install openai`
- Create an account on Matthew’s Strategy Hub machine (no need to read research material)

---

### Advisor Input (Ning @ 9:00am)
- **React.JS:**  
  - Confirm with Matthew before switching fully to React  
  - Ning recommends React for UI
  - Next meeting will be more about the project

---

## Deliverables & Milestones

- **UI Milestones:**  
  - Replicate Claude.ai layout using React.JS
  - Add chat functionality via JoeyLLM API

- **Back-End / Orchestration:**  
  - Setup `main.py` for JoeyLLM locally
  - Ensure Python environment is properly configured

- **Coordination Tools:**  
  - Invite Ning to:
    - Discord Server  
    - GitHub Repository  

---

## Assignment of Tasks

- **Team:**  
  - Get Next.js running locally
  - Research Vercel deployment
  - Write a weekly report (progress, blockers, mistakes)

---

## Next Meeting / Sprint Preview

- **Next Meeting:** August 5, 2025  
- **Sprint Preview Goals:**
  - Working demo of JoeyLLM chat UI
  - Smooth backend–frontend integration
  - Reflect on what worked/didn’t (document in issues and report)
  - Prepare questions/feedback for Matthew and Andy


