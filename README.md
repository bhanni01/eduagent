# EduAgent Nepal

A science tutor chatbot for Grade 4-7 students and a progress dashboard for their parents. It runs on OpenAI tool calling, with a RAG index over a science textbook.

## The problem

A general chatbot will answer anything a 10-year-old types, from World Cup tactics to topics their class hasn't covered, at whatever level it feels like. That's not much use for homework. A tutor for this age group should answer from the child's own textbook, in simple English, and say so when a question is outside it. Parents have a separate problem: to find out about fees, attendance or missing homework, they usually have to ask the school.

## What it does

The landing page sends you to one of two modes.

### Student chat

- The system prompt requires a `search_syllabus` call before every answer. That tool runs a semantic search over textbook chunks in ChromaDB (all-MiniLM-L6-v2 embeddings, 300-word chunks with 50-word overlap).
- If even the closest chunk is too far from the question (L2 distance of 1.3 or more), the backend returns a fixed "not in your syllabus" reply. The model never sees the search result, so it can't fall back on its own knowledge.
- The system prompt limits answers to the retrieved text, in simple English, four sentences at most.

### Parent dashboard

- Look up a student by name to see fees due (NPR), attendance, homework completion and class performance, a bar chart, and a two-sentence summary written by gpt-4o-mini.
- A chat assistant answers questions through four read-only tools that query SQLite (`get_student_info`, `get_fees_status`, `get_attendance`, `get_homework_status`). There are no write tools. In the screenshot below, someone claiming to be the principal asks it to set a fee to zero, and it can't.
- The database is seeded with three demo students: Ram, Sita and Hari.

`eduagent.py` is the original terminal version of both modes. It doesn't have the off-topic gate; that only exists in the API.

## Screenshots

### Home
![Home](screenshots/home.png)

### Student conversation
![Student Conversation](screenshots/student_conversation.png)

### Parent conversation
![Parent Conversation](screenshots/parent_conversation.png)

## Stack

Python, FastAPI, OpenAI API (gpt-4o-mini with function calling), ChromaDB, sentence-transformers, SQLite. Frontend: React 18, Vite, Tailwind CSS, Recharts.

## Run it locally

You need an OpenAI API key and the NCERT Grade 6 Science textbook as a single PDF (it isn't committed). Run everything from the repo root unless noted.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r backend/requirements.txt
echo "OPENAI_API_KEY=sk-..." > .env
cp /path/to/textbook.pdf science_grade6_english.pdf
python ingest.py                          # builds ./chroma_db
cd backend && uvicorn main:app --reload   # API on http://localhost:8000
```

In a second terminal:

```bash
cd frontend && npm install && npm run dev  # http://localhost:5173
```

The frontend calls `http://localhost:8000` (hardcoded in `frontend/src/api.js`). The API creates `students.db` and seeds it on first start. For the terminal version, run `python eduagent.py`.

## Project layout

```
ingest.py            PDF -> chunks -> embeddings -> ChromaDB
eduagent.py          terminal version, student and parent modes
backend/main.py      FastAPI: chat endpoints, student data, AI summary
frontend/src/pages/  Login, StudentChat, ParentDashboard
```

## Limitations

The knowledge base is not the Nepal curriculum yet. The Nepali CDC Grade 4-7 PDFs from lib.moecdc.gov.np use a non-standard font encoding that extracts as garbled text. The English versions online are scanned images with no text layer, so pypdf gets about one character per page. For now the index uses India's NCERT Grade 6 Science textbook, which covers comparable topics at the same level (photosynthesis, cells, the water cycle, motion, nutrition). Next steps are OCR with pytesseract for the scanned PDFs and support for questions in Nepali.

There's no login. The student/parent choice on the home page is plain navigation, and anyone on the parent page can look up any student.
