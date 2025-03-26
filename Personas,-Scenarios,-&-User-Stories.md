# **Persona: Alex, a Cybersecurity Analyst**

Alex, age 34, is a cybersecurity analyst at a medium-sized tech. company in Canberra. He has been working in network security for over seven years, specialising in threat detection and incident response. He holds a degree in Computer Science majoring in cyber security. His role involves monitoring network traffic, analysing security alerts, and responding to cyber threats to protect company assets. 

Alex has extensive experience with security tools such as SIEMs, firewalls, and endpoint protection software. However, he finds that traditional intrusion detection systems generate too many false positives, leading to wasted time and inefficient investigations. He is particularly interested in AI-driven security solutions that can intelligently distinguish between real threats and harmless anomalies. 

He sees the potential of ModelWorks' Intrusion Detection AI in reducing manual effort by providing more accurate, real-time alerts. Alex wants a system that integrates seamlessly with existing security tools, offers a clear and actionable dashboard, and improves over time by learning from new attack patterns. For him, the success of an AI-powered security solution depends on its ability to balance automation with human oversight, ensuring his team can respond quickly and effectively to emerging cyber threats. 

## Scenarios

### **1. Smarter Threat Detection with ModelWorks’ Intrusion Detection AI**  

Alex starts his morning by logging into his company’s Security Information and Event Management (SIEM) system. As usual, he’s greeted by a flood of security alerts—many of which turn out to be false positives. Sifting through them to identify real threats is time-consuming and frustrating. However, ever since his company integrated **ModelWorks’ Intrusion Detection AI**, Alex’s workflow has significantly improved.  

Instead of manually reviewing thousands of alerts, Alex relies on the AI-powered system to **prioritize high-risk threats** and **filter out false positives**. The system continuously learns from historical attack patterns and adapts to new threats, ensuring that Alex’s team can focus on genuine security incidents rather than wasting time on harmless anomalies.  

One afternoon, the AI detects an **unusual spike in network traffic** coming from an internal server that typically has low activity. The system flags this as **a potential lateral movement attack**, where an attacker moves through the network to access sensitive data. Unlike traditional rule-based systems that might overlook such anomalies, ModelWorks’ AI **correlates multiple weak signals**—including failed authentication attempts and unusual access times—to identify a real threat.  

Alex receives an **actionable alert** on his dashboard, detailing the suspicious activity with **a confidence score and suggested response actions**. Using the system’s intuitive **threat visualization tool**, he quickly assesses the situation and escalates the incident to his team. Within minutes, they isolate the compromised machine, preventing further damage.  

Thanks to ModelWorks’ **real-time AI-driven detection**, Alex and his team have **reduced response time**, minimized false alarms, and **strengthened the company’s overall security posture**. Instead of spending hours manually reviewing logs, Alex can now focus on **strategic threat prevention and proactive security measures**—making his job more efficient and impactful.


## **User Stories for Alex, the Cybersecurity Analyst**  

1. **AI-Powered Threat Prioritization**  
   **As a** cybersecurity analyst,  
   **I want** ModelWorks’ Intrusion Detection AI to automatically prioritize high-risk threats,  
   **So that** I can focus my time on investigating real security incidents rather than filtering out false positives.  

2. **Seamless Integration with Existing Security Tools**  
   **As a** cybersecurity analyst,  
   **I want** ModelWorks’ Intrusion Detection AI to integrate seamlessly with my company’s SIEM and firewall solutions,  
   **So that** I can access all security alerts in a single interface without needing to switch between different tools.  

3. **Real-Time Anomaly Detection**  
   **As a** cybersecurity analyst,  
   **I want** the AI to detect unusual patterns in network traffic in real time,  
   **So that** I can quickly identify and respond to potential security breaches before they escalate.  

4. **Threat Context and Correlation**  
   **As a** cybersecurity analyst,  
   **I want** the AI to correlate weak security signals such as failed authentication attempts and unusual access times,  
   **So that** I can get a clearer picture of emerging threats without needing to manually cross-check different logs.  

5. **Actionable Alerts with Confidence Scoring**  
   **As a** cybersecurity analyst,  
   **I want** the AI to generate alerts with confidence scores and suggested response actions,  
   **So that** I can quickly assess the severity of a threat and take appropriate action.  

6. **Threat Visualization and Investigation Support**  
   **As a** cybersecurity analyst,  
   **I want** the AI system to provide an intuitive threat visualization tool,  
   **So that** I can easily analyze suspicious activity and explain findings to my team.  

7. **Adaptive Learning for Continuous Improvement**  
   **As a** cybersecurity analyst,  
   **I want** ModelWorks’ AI to continuously learn from new attack patterns and security responses,  
   **So that** its threat detection capabilities improve over time, reducing false positives and increasing accuracy.  

8. **Rapid Incident Response**  
   **As a** cybersecurity analyst,  
   **I want** the AI to help me quickly detect and isolate compromised machines,  
   **So that** I can mitigate threats before they cause significant damage to company assets.  

9. **Proactive Security Enhancement**  
   **As a** cybersecurity analyst,  
   **I want** ModelWorks’ AI to provide insights on emerging cybersecurity threats,  
   **So that** I can implement proactive security measures to protect against future attacks.  

10. **Balancing AI Automation with Human Oversight**  
   **As a** cybersecurity analyst,  
   **I want** the AI to balance automation with human decision-making,  
   **So that** I remain in control of security operations while leveraging AI-driven efficiencies.  



# **Persona: Adam, a Student Developer**

Adam, age 20, has lived in Canberra for most of his life and is a third-year Software Engineering student at ANU. Adam’s deep passion for AI is what drives him to work in the ModelWorks team as part of the Tech Launcher course. Through this project, he aims to learn how to deploy models in real-world applications, a skill he plans to leverage when starting his own AI solutions business. 

After his first briefing with the stakeholder, he and his team is told that the main focus of this project will be building an AI deployment pipeline. This pipeline is critical because it will allow any AI model to be seamlessly integrated and deployed, making it a reusable and scalable solution for various applications. The system will incorporate Gradio for the front end, Ollama to pull AI models, Chroma for database management, and LangChain to connect all components, all within containers to ensure seamless deployment and scalability. 

Since the ModelWorks project involves building multiple AI-driven projects, having a robust pipeline will enable Adam and his team to streamline deployments, experiment with different models, and iterate quickly. Additionally, once this pipeline is successfully built, Adam can replicate it at home, adapting it for his own startup ideas.  

## Scenarios

### **1. Streamlined AI Deployment for Product Review Sentiment Analysis**

*After successfully building an AI deployment pipeline for a previous project, Adam’s team is tasked with deploying a new AI model for a stakeholder with a very tight deadline. The AI model needed this time is a sentiment analysis model, designed to analyze customer reviews and predict whether the review is positive, neutral, or negative. Since Adam’s team has already set up a deployment pipeline, the process is much more streamlined.* 

*The first task Adam and his team need to do is update the front end using Gradio. Since Gradio is already integrated into their pipeline, they only need to modify the Gradio Python file to adjust the user interface as per the stakeholder’s needs and allow for input of product review as text.  Next, Adam’s team uses Ollama to pull a pre-trained sentiment analysis model that’s suitable for classifying product reviews. The model is selected based on its previous training and ability to handle textual data efficiently.*  

*Once the model is in place, the next step is to fine-tune it with product review data. Adam’s team uses Chroma (already integrated in the pipeline) to store and organize product review data as vector embeddings, including metadata such as product ratings (from 1 to 5 stars) and categories (electronics, books, clothing, etc.). They pull relevant data from the online store’s database, which helps fine-tune the sentiment analysis model, enabling fast retrieval and enhancing predictions based on additional context like product type and review ratings.*

*The processed review data is fed into the model to fine-tune its predictions. Since LangChain is already integrated into the pipeline, it allows Adam’s team to seamlessly link the model, the Gradio UI, and the database, ensuring smooth communication between all components. This integration enables the team to efficiently manage the system and ensure its smooth operation.*

*Finally, since all the components are already set up in containers, Adam and his team are able to deploy the AI model quickly and efficiently. The containerized system ensures that the deployment is consistent, scalable, and easily transferable across environments. The AI deployment pipeline that Adam and his team built enables them to deploy this new model within a matter of hours, meeting the tight deadline with ease.*

### **2. Running Out of Time**

*Due to the inexperience with the many tools he has to use, Adam finds himself spending more time seeking help on Google rather than doing what he was supposed to do.  It does not help that he lives in a small place like Canberra, so he does not know who to refer to for any assistance.  This has resulted in him losing a lot of time, which he would rather spend on working on his start-up.*

*Not wanting to be stuck anymore, Adam decides to refer to Modelworks' repository for its pipelines as a guidance for his Tech Launcher task.  It comes with plenty of documentation (through both its wiki and its sprint boards) and was written by people who were once in the same situation as him.  Through this, he is able to learn new tools (such as Gradio, Ollama, Chroma, and LangChain), follow certified software development practices (such as Agile, containerisation), and closely follow how a pipeline can be made from scratch, all in one place.  It helps that the Modelworks repository is easily accessible.  Instructions contained in the documentation also allow him to make a similar product to the one Modelworks was able to make, which allows him to get a feel of how to build a pipeline for both his school tasks and his personal start-up.*

*As a result, he feels like this could help him both understand the content, do his task better, and be able to take part in his hobbies, in a stress-free and efficient way.*

## **User Stories for Adam, the Student Developer**  
### Streamlined AI Deployment for Product Review Sentiment Analysis

### Streamlined AI Deployment for Product Review Sentiment Analysis
### Streamlined AI Deployment for Product Review Sentiment Analysis

1. **As a developer**,  
   I want to update the Gradio front-end UI within the pre-built deployment pipeline  
   So that I can meet the stakeholder's specific needs for allowing easy input of product review text.

2. **As a developer**,  
   I want to pull a pre-trained model from Ollama using the pre-built pipeline  
   So that I can deploy a suitable model for analyzing product reviews with minimal setup.

3. **As a developer**,  
   I want to organize and store product review data as vector embeddings in Chroma within the pipeline  
   So that I can fine-tune the model with enriched data, including product ratings and categories, to improve prediction accuracy.

4. **As a developer**,  
   I want to integrate the model, Gradio UI, and database using LangChain in the pipeline  
   So that the different components communicate seamlessly, ensuring a smooth operation of the entire system.

5. **As a developer**,  
   I want to containerize the system using the pre-built pipeline  
   So that the model is deployed consistently and can scale across multiple environments without reconfiguration.

6. **As a developer**,  
   I want to access the pre-built AI deployment pipeline  
   So that I can quickly deploy the model, leveraging pre-integrated components like Gradio, Ollama, Chroma, and LangChain, to save time and meet tight deadlines without rebuilding the system from scratch.

### Running Out of Time

1. **As a developer**,  
   I need to refer to the ModelWorks repository for guidance on setting up pipelines  
   So that I can learn new tools (Gradio, Ollama, Chroma, LangChain) and follow best practices to complete my Tech Launcher task.

2. **As a developer**,  
   I need to follow Agile and containerization best practices from the ModelWorks documentation  
   So that I can follow a structured approach to building my pipeline for both school tasks and my start-up.

3. **As a developer**,  
   I want to complete my task efficiently and with less stress  
   So that I can balance my school projects and personal start-up endeavors.
