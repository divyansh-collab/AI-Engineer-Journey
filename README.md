<div align="center">

# 🚀 AI Engineer Journey

**A structured, hands-on roadmap documenting my progression into AI Engineering — from core foundations to production-ready RAG pipelines and LLM applications.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-In%20Progress-2ea44f?style=for-the-badge)](https://github.com/divyansh-collab/AI-Engineer-Journey)
[![Last Commit](https://img.shields.io/github/last-commit/divyansh-collab/AI-Engineer-Journey?style=for-the-badge&color=blue)](https://github.com/divyansh-collab/AI-Engineer-Journey/commits/main)

</div>

---

## 📌 About This Repository

This repository tracks my week-by-week learning, experiments, and end-to-end projects in **AI Engineering**. Each folder corresponds to a dedicated weekly module containing code implementations, notes, and mini-projects.

---

## 🗺️ Weekly Progress Roadmap

| Week | Module / Focus | Status | Folder |
| :---: | :--- | :---: | :---: |
| **Week 1** | AI Engineering Foundations & Core Concepts | ✅ Completed | [`/week1`](./week1) |
| **Week 2** | Applied AI Learning & Hands-On Projects | ✅ Completed | [`/week2`](./week2) |
| **Week 3** | YouTube Scraper & RAG Pipeline (`ytscraper/ytrag`) | ✅ Completed | [`/week3`](./week3) |
| **Week 4** | Advanced AI Workflows *(Coming Soon)* | 🚧 In Progress | [`/week4`](./week4) |
| **Week 5** | Agents & Evaluation *(Coming Soon)* | ⏳ Planned | [`/week5`](./week5) |
| **Week 6** | Capstone & Deployment *(Coming Soon)* | ⏳ Planned | [`/week6`](./week6) |

---

## ✨ Featured Project: YouTube RAG Pipeline (`week3`)

A modular Retrieval-Augmented Generation (RAG) system built to ingest YouTube playlists, transcribe video content, generate embeddings, index vectors, and evaluate retrieval quality.

### Core Modules (`week3/ytscraper/ytrag/`)
* **`playlist.py`** — Extracts video metadata and URLs from YouTube playlists.
* **`transcribe.py`** — Handles audio/transcript extraction for downstream processing.
* **`embed.py`** — Converts text chunks into dense vector embeddings.
* **`index.py`** — Builds and manages the vector index for fast semantic retrieval.
* **`models.py`** — Defines data structures, schemas, and model configurations.
* **`evaluate.py`** — Benchmarks and evaluates RAG retrieval and generation performance.
* **`util.py`** — Shared helper functions and pipeline utilities.

---

## 📂 Repository Structure

```text
AI-Engineer-Journey/
├── week1/                  # Week 1 fundamentals & exercises
├── week2/                  # Week 2 learning & mini-projects
├── week3/
│   └── ytscraper/
│       └── ytrag/          # YouTube RAG pipeline modules
│           ├── embed.py
│           ├── evaluate.py
│           ├── index.py
│           ├── models.py
│           ├── playlist.py
│           ├── transcribe.py
│           └── util.py
├── Syllabus.md             # Full course & learning syllabus
├── .gitignore
└── README.md
```

---

## 🛠️ Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/divyansh-collab/AI-Engineer-Journey.git](https://github.com/divyansh-collab/AI-Engineer-Journey.git)
   cd AI-Engineer-Journey
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## 👨‍💻 Author

**Divyansh Mishra**  
[![GitHub](https://img.shields.io/badge/GitHub-divyansh--collab-181717?style=flat-square&logo=github)](https://github.com/divyansh-collab)

---

<div align="center">
  <sub>⭐ Star this repo if you find these AI Engineering resources helpful!</sub>
</div>
