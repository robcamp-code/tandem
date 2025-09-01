# Tandem Project Plan  


## 📘 Overview
Tandem is a GENAI itinerary generator who's main goal is to showcase how increased transparency between human and AI systems improves the overall interaction quality for the user. The travel itinerary will be a full stack web app with a simple react chat frontend and a python backend.

Every time a user enters the chat they will be randomly assigned one of the follwing modalities (on the backend without their knowledge):
  - No Confidence  
  - AI Confidence (structured output includes confidence score)  
  - User Confidence (user provides confidence input on frontend)  
  - Both

The user will proceed to plan their trip. Following the interaction with the AI bot they will be prompted to give feedback on their conversation. This could be done in two ways:
- Thumbs up or Thumbs Down
- Rank on a scale of 1 -10

## 🛠️ Tech Stack  
### Backend  
- **FastAPI** – main API framework  
- **LangChain** – orchestration, prompt templates, structured output  
- **OpenAI API** – LLM inference (planning, itinerary generation)  
- **PostgreSQL (AWS RDS)** – structured storage for conversations, modalities, metadata, questionnaire results  
- **SQLAlchemy + Alembic** – ORM + migrations  
- **Pydantic** – schema validation  
- **Docker** – containerization  
- **Optional: PGVector / Weaviate / Pinecone** – vector DB for RAG travel data  

### Frontend  
- **React (Vite or Next.js)** – frontend framework  
- **ShadCN/UI + Tailwind** – styling and components  
- **React Query** – API calls + caching  
- **Simple UI for chat + modality toggle + questionnaire**  

### Infrastructure / Deployment  
- **AWS ECS or Lambda** – backend hosting  
- **AWS RDS (Postgres)** – database  
- **AWS S3** – optional, storing logs or exports  
- **CI/CD** – GitHub Actions for testing + deploys  

---

## 📅 Project Plan  

### Week 1 (Sept 1 – Sept 7) ✅  
- Project setup (FastAPI skeleton, React skeleton, repo organization)  
- Define **API specs**
- Define **DB schema** (ENTITIES: interaction, messages, feedback)  
- Choose **deployment pipeline** (Docker + AWS setup basics)  

---

### Week 2 (Sept 8 – Sept 14)  
- Implement **Modalities Mechanism** - user gets randomly assigneda one of the following modalities upon entering the application:  
  - No Confidence  
  - AI Confidence (structured output includes confidence score)  
  - User Confidence (user provides confidence input on frontend)  
  - Both
- Backend: FastAPI routes for conversations + DB storage (store prompt, response, confidence, modality).  
- LangChain: Finalize **prompt templates + structured outputs** for confidence.  
- Frontend: Basic chat interface with **modality toggle**.  

**Milestone 1 (Sept 15):**  
- Working backend API + DB storing interactions with modality flag.  
- Frontend can send/receive basic conversations with modality toggle.  

---

### Week 3 (Sept 15 – Sept 21)  
- RAG pipeline - A Jupyter notebook with a high quality RAG pipeline for itinerary planning leveraging langchain and vector dbs.
---

### Week 4 (Sept 22 – Sept 28)  
- Deploy the RAG pipeline and replace simple F string calls

**Milestone 2 (Sept 29):**  
- End-to-end system:  
  - User is properly assigned modality
  - AI generates itinerary with custom langchain pipeline.  
  - User provides confidence + feedback  
  - All interactions and feedback stored in DB
---

### Week 5 (Sept 29 – Oct 5)  
- Improve the RAG
- Improve overall UI look and feel   

---

### Week 6 (Oct 6 – Oct 12)  
- **testing/debugging** (edge cases, invalid input, DB load).   
- Add **data exports** (OPTIONAL: CSV of conversations + modality + feedback scores).  
- Polish UX for demo.  
