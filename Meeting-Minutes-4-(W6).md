# Meeting Minutes

**Date:** March 26, 2025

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
- Build an AI that can go out to the web and return data to the user.
- Improve the UI of the webpage.
- Define the scope for building a [defence/weather/anything-else] chatbot for this session.

---

## Discussion

### Whiteboard Session & Approach
- **Session Goal:**  
  Determine what needs to be built during the current session.
- **Key Discussion Points:**  
  - “We are trying to build a [defence/weather/anything-else] chatbot this session.”  
  - AI: Ollama
  - UI: Gradio
  - API: Langchain
  - Database (Not now)

### Files & Components to Develop
- **main.py:**  
  - The primary script containing the core logic (tracked via Git).
- **Gradio Integration File:**  
  - A dedicated Python file to set up the Gradio frontend.
- **LangChain Integration File:**  
  - A separate Python file for handling LangChain functionality.
- **Dockerfile:**  
  - Contains setup instructions (using package managers like `apt` and `yum`).  
  - *Note:* Refer to our ModelWorks Dockerfile available in the Dockerfile repository branch.
- **Bash Script:**  
  - A script for automating container operations and setups.

### Infrastructure & Coordination
- Docker Hub is not set up yet, so continue using the existing repository for Docker images.
- Ensure that pushing updates to the container is working properly so that team members (e.g., Matt) can pull the latest version.
- Maintain up-to-date project board, documentation, and webpage.
- Consider integrating brief morning stand-ups if the team feels it will enhance coordination.

### Reflection
[White board notes](https://media.discordapp.net/attachments/1346623704355831924/1354279621276864583/IMG_4742.jpg?ex=67e4b6af&is=67e3652f&hm=74aea119388df7cc033768c8ac4cc4df7a6795918c954ca0ef0b2813bba16fcf&)
---

## Next Meeting / Sprint Preview

**Next Sprint Focus:**  
- Begin building an AI that can ***fetch data from the internet*** and return it to the user.

**Agenda for Next Meeting:**
1. Review and test the current session's build.
2. Confirm integration of all files (main.py, Gradio, LangChain, Dockerfile, and Bash script).
3. Address any issues with Docker container push/pull.

---

## Action Items (Due by Next Meeting)

- **Development Team:**
  - Finalize and integrate the development of main.py, the Gradio integration file, and the LangChain integration file.
  - Test the container push/pull workflow and report any issues.
- **Documentation & Infrastructure Team:**
  - Update the project board, documentation, and webpage with the current session's progress.
