## **Milestone 1: Infrastructure Setup (End of Term 1)**

By the end of Term 1, the team will establish the core infrastructure required for AI development. This includes setting up Gradio, Chroma, Ollama, and LangChain, ensuring a seamless foundation for building AI chatbots and AI-driven systems. The goal is to have a fully functional development environment that allows for rapid prototyping and deployment of AI solutions starting from Term 2.

**Current State:** Done

## **Milestone 2: Build Interactive User Interface (UI) (By the end of Sprint 3)**

Purpose: Deliver a functional UI that lets users interact with the AI and reflects stakeholder expectations.

- Use Gradio for immediate UI development; Open WebUI for future transition.
- Brand the UI ("Model Works"), accept user prompts, and display AI responses.
- Gather feedback and refine the UI iteratively.
- Success: Document via screenshots; achieve stakeholder satisfaction.

**Current State:** Done

## **Milestone 3: Create Flexible AI Deployment Pipeline (By the end of Sprint 3)**

Purpose: Develop scripts and orchestration tools to enable modular deployment of AI models and UI layouts. This is very important because it is a core functionality to allow the JoeyLLM to connect to ModelWorks infrastructure.

- Script to toggle UI layouts via file paths.
- Set up Docker orchestration using Docker Compose to manage services easily.
- Success: Proven ability to interchange components; tested for flexibility and smooth container orchestration.

**Current State:** Done

## **Milestone 4: Deploy UI to Model Works Web Interface (By the end of Sprint 3)**

Purpose: Make the AI chatbot accessible via the public-facing Model Works website.

- Integrate the developed UI with the Model Works web frontend.
- Ensure the chatbot is live and usable through the website's main domain or subpath.
- Set up secure access and verify functionality in production.
- Success: Users can interact with the chatbot directly from the website.

**Current State:** Done

## **Milestone 5: Integrate Real-Time Web Search via Ollama API (By end of Sprint 4)**

Purpose: Enable live web search functionality within the application through an API connected to Ollama, delivering real-time, relevant information to users.

- Implement direct integration with the Ollama-connected API for live search queries.
- Optionally develop an abstraction layer for flexibility and maintainability.
- Add a caching mechanism to reduce redundant API calls and improve performance.
- Ensure robust error handling, logging, and resilience to network/API failures.
- Success: Feature delivers real-time, accurate results in-app; passes all tests; fully documented and secure.

**Current State:** In Progress

## **Milestone 6: Connect current implementation into AWS Cloud (By end of Sprint 4)**

Purpose: Storage for data, getting more computing power, automation, allows access to AWS tools, and hosting applications.

- Store files, databases, and datasets (helps with features such as chat history).
- Hosting the website and/or software. 
- Run virtual servers and perform high-performance computing.
- For future use this allows us to get access to AWS tooling which can help for (automation, CI/CD pipeline, networking security and monitoring). 

**Current State:** To do

## **Milestone 7: Chat history functionality (By end of Sprint 4)**

Purpose: Allow the model to successfully recall conversations with a user. 

- Model remembers AI's and user's conversations.
- Potential: Have multiple chat pages (just like Chat-GPT). Each page should have its own conversation memory. Should not mix conversations nor should it forget conversations.
- Store conversation history on AWS Cloud. 

**Current State:** To do

## **Milestone 8: Connect current implementation into AWS Cloud (self-made milestone)**

Purpose: This model switching feature is directly required for JoeyLLM (when JoeyLLM has an API of some sort to connect).

- AI container script for simple model switching (e.g., Ollama models).
- Allows us to switch models based on confidence score. 

**Current State:** To do

