# Hi, I'm Heewon 🤠

> New-grad AI Engineer. I build RAG and LLM services, and I care about how they're evaluated.
> Before I build a feature, I measure how much it could help. After I build it, I measure it again.

## 🔭 Now

- Finished an NLP internship at ShiningLion (Oct – Nov 2026)
- Completed LikeLion AI NLP Engineer Bootcamp (5th cohort)
- B.S. Computer Engineering, Kyonggi University (Feb 2027)
- Looking for a new-grad AI / NLP engineer role

## 📏 How I work

- **Measure the ceiling first.** I estimate how much a feature could help before I build it.
- **Remove what doesn't pay off.** I dropped a domain filter, RRF hybrid search and four LLM query-rewriting methods after measuring them.
- **Check the eval set before trusting the number.** I audited golden sets and corrected for unjudged results before writing a conclusion.

## 💼 Experience

**ShiningLion** · NLP Intern — Oct – Nov 2026
LionTrack, natural-language Q&A for an education operations portal · Team of 7, NLP owner
- Built intent classification and PDF passage search with local embeddings (BGE-m3-ko) and pgvector, without a paid LLM API
- Compared BM25, embeddings and RRF on the same 64 questions: top-1 intent accuracy 60.9% / 90.6% / 82.8%. I kept embeddings only, because RRF broke 7 questions and fixed only 2
- Swept the answer threshold from 0.50 to 0.80 and proposed 0.70: wrong direct answers went from 4 to 0 on the 64-question set
- Fixed DB connection pool exhaustion: indexing jobs held connections while they waited for locks. Now they release the connection and retry, and a failed reindex keeps the existing search results
- `FastAPI` `PostgreSQL` `pgvector` `BGE-m3-ko` `pytest`

## 🛠 Projects

**예솜24** · RAG chatbot and admin system for KDIC (예금보험공사) · Team of 5, Jul – Sep 2026
- Before building multi-query decomposition, I tested it with hand-split sub-questions. Recall@5 went from 0.556 to 0.778 on 15 compound questions, so I built it
- Audited the golden set that both evaluation and the production classifier used: 10 integrity checks and 1-NN label consistency. Fixed 29 items (851 → 849)
- Compared BM25, Dense and Hybrid retrievers on our own evaluation set, then settled on Dense
- Backend: chat API response schema (answer / out of scope / fallback / error), admin session auth with lockout and re-auth, personal data masking that leaves dates, amounts and URLs readable, integration tests
- Team result on a held-out set of 89 questions: Recall@5 0.922 → 0.956, source accuracy 0.317 → 0.785
- `LangChain` `FastAPI` `Supabase (pgvector)` `HyperCLOVA X` `Qdrant → pgvector migration`

**Model Scout** · Recommends AI models and datasets that fit a service idea · Team of 4, Sep – Dec 2026
- Owned public-data recommendations: an LLM reranks the top 20 candidates in one call. Hit@3 went from 79.1% to 97.7% and MRR@10 from 0.644 to 0.944 (43 questions with exact answers)
- Built a hypergraph that links 4,017 models and 19,130 datasets to concepts such as task, language and commercial use: 181,549 links, each recorded with how it was linked and how confident it is
- Tested Rewrite, Decomposition, Multi-Query and HyDE on model-name queries. None beat the baseline, and latency rose 7–11×, so I kept a name lookup with no LLM call
- Found that counting unjudged candidates as misses made the drop look bigger than it was. I corrected the metric and rewrote the conclusion
- Deployment: the local check opens the production DB read-only, the verified release is the one that ships, releases can be rolled back, and GitHub Actions deploys automatically
- `LangGraph` `FastAPI` `pgvector` `OpenAI API` `Docker` `GitHub Actions`

**edu-agent-lab** · MCP-based agent for searching and preparing lesson materials · 2-person side project during the bootcamp, Jul – Oct 2026
- Search over 5,789 curriculum standards: every method scored 19/19 on the official eval set, so it could not pick a method. We built 22 comparison cases, used them to compare our two implementations, and merged them into one
- No-answer queries still returned results. A cosine threshold could not separate them, so we return nothing when BM25 finds no match: noise results 33 → 1 (38 cases)
- Character 2-grams instead of a morpheme tokenizer, which split compound words: top-1 6/10 → 8/10
- `MCP` `Notion API` `BGE-m3-ko` `rank-bm25` `OpenAI API`

**VODA** · Defect inspection and quality management for reflective film · Team of 6, Jun – Aug 2025
- Compared ResNet, EfficientNet, YOLOv8n and YOLOv8s. Chose YOLOv8n, because 1.1 ms less per image mattered more on the conveyor than 1.1%p mAP
- Redesigned the augmentation pipeline: mAP 0.71 → 0.92, Recall 0.63 → 0.86
- Set the operating threshold at conf 0.38, the F1 peak of the F1–confidence curve
- Auto-labeling pipeline and auto-retraining trigger when 100 defect images accumulate in GCS
- Next.js admin dashboard connected to the inference API
- `YOLOv8` `Albumentations` `Docker` `GitHub Actions` `GCS` `Next.js`

**Meme-Insight** · Meme coin information dashboard with HyperCLOVA X · Team of 3, 2025
- Fetches live price, news and search-trend data and adds it as context before generating answers
- Built the coin search and price panel
- `HyperCLOVA X` `Node.js` `Express` `Redis`

**배우다** · AI welfare service for older adults (graduation project) · Team of 6, 2025
- Project planning lead, UI/UX, frontend, UAT with older adults and social workers
- `Next.js` `Zustand` `Kakao Maps API`

## 🏆 Awards

- 2026.09 LikeLion AI NLP Bootcamp — Excellence Award (예솜24)
- 2025.08 K-Softvation Showcase — Excellence Award (VODA)
- 2025.07 Industry-Academia Capstone Design Competition — Bronze
- 2025.06 KIIT Summer Conference — Best Paper Award (co-author)
- 2025 Mirae Asset × NAVER Cloud AI Festival — Advanced to main round (Meme-Insight)

## ⚙️ Stack

Python · PyTorch · YOLOv8 · OpenCV  
LangChain · LangGraph · pgvector · BGE-m3-ko · HyperCLOVA X / OpenAI API  
FastAPI · PostgreSQL · pytest · Next.js · TypeScript  
Docker · GitHub Actions · GCP

## 🌱 Learning

- LLM / RAG evaluation
- Agents and MCP
- Serving and operating AI services

## 🎾 Life

Exercise · Game · Continuous Learning
