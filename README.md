# 📘 Tandem Project Plan  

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
- Define **API specs** (endpoints for conversation, modalities, DB storage)  
- Define **DB schema** (conversations, turns, modality type, confidence values, questionnaire results)  
- Choose **deployment pipeline** (Docker + AWS setup basics)  

---

### Week 2 (Sept 8 – Sept 14)  
- Implement **Modalities Mechanism**:  
  - No Confidence  
  - AI Confidence (structured output includes confidence score)  
  - User Confidence (user provides confidence slider/input on frontend)  
  - Both  
- Backend: FastAPI routes for conversations + DB storage (store prompt, response, confidence, modality).  
- LangChain: Finalize **prompt templates + structured outputs** for confidence.  
- Frontend: Basic chat interface with **modality toggle**.  

**Milestone 1 (Sept 15):**  
- Working backend API + DB storing interactions with modality flag.  
- Frontend can send/receive basic conversations with modality toggle.  

---

### Week 3 (Sept 15 – Sept 21)  
- Implement **user confidence input** (slider or numeric scale 1–5).  
- Backend: store **user-provided confidence** with conversation turn.  
- End-of-chat **questionnaire** (e.g., Likert-scale on trust, usefulness, satisfaction) added to frontend.  
- Store questionnaire results in Postgres.  

---

### Week 4 (Sept 22 – Sept 28)  
- Build **Itinerary Generation Agent**:  
  - Base agent: multi-day trip with activities  
  - Add **tool calling** (date calculator, weather API, currency conversion, etc.)  
- Optional: integrate **RAG over travel dataset** (using PGVector or external vector DB).  
- Backend: persistence of agent’s tool usage and outputs.  
- Frontend: show itinerary in simple card/list view.  

**Milestone 2 (Sept 29):**  
- End-to-end system:  
  - User can pick modality  
  - AI generates itinerary with tool use  
  - Confidence shared according to modality  
  - User provides confidence + questionnaire feedback  
  - All stored in DB  

---

### Week 5 (Sept 29 – Oct 5)  
- Extend agent with **custom features**:  
  - RAG-enhanced recommendations (restaurants, attractions, transport info)  
  - Handle **refinement loop** (user asks for changes, agent updates plan).  
- Backend: more tool integrations (flight lookup mock, maps API).  
- Improve **prompt engineering** for confidence calibration.  
- Deploy staging environment (frontend + backend + DB) on AWS.  

---

### Week 6 (Oct 6 – Oct 12)  
- End-to-end **testing/debugging** (edge cases, invalid input, DB load).  
- Ensure questionnaire responses are being captured reliably.  
- Add **data export** (CSV of conversations + confidence + questionnaire).  
- Polish UX for demo (focus on clarity, not visualization).  
- Prepare
