<h1 align="center">Hi 👋, I'm Cem</h1>
<h3 align="center">iOS Engineer learning and building with AI engineering</h3>

<p align="center"> <img src="https://komarev.com/ghpvc/?username=cemtitor&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" /> </p>

I'm an iOS engineer with 4+ years of experience. I worked on money-transfer flows at one of Turkey's largest banks, in a digital banking app with 10M+ users. I'm now learning AI engineering hands-on: RAG, agents, MCP and tool calling.

## 🔭 What I'm working on

- **[turkish-legal-rag-eval](https://github.com/CemTitor/turkish-legal-rag-eval)** · [live demo](https://turkish-legal-rag.streamlit.app): a citation-grounded RAG over Turkish law, measured on a 100-question golden set from real Q&A sources
  - **0.93 faithfulness, 0.83 citation precision** (LLM-as-a-judge, checked against a second judge)
  - Cross-encoder reranker: Recall@5 0.925 → **0.985**
  - Retrieval vs generation failures: **88%** of wrong answers had the right article in context, so the bottleneck is the 7B model, not search
  - Hybrid search (BM25 + RRF) did *not* beat dense: colloquial questions vs formal legal text
  - TÜBİTAK BİLGEM's Turkish Bilge-embedding-1B beat bge-m3 at Recall@1
  - MCP agent with tool calling (8/8 correct tool choice), CI regression gate
  - *Python, Qdrant, Ollama, FastAPI, TypeScript MCP, Streamlit, Docker*
- **DentWise**: an iOS dental appointment app with patient and dentist roles (SwiftUI, MVVM, Firebase, StoreKit 2, Sign in with Apple/Google, TR/EN localization), in App Store review.

## 💼 Background

- iOS Engineer at a major Turkish bank
- AI Applied Engineer (Flutter, project-based)
- Software Engineer Intern at Bosch and Atsign (a Silicon Valley startup)
- Learning: Claude Academy (Claude Platform, MCP), Stanford CS193p

## 🧠 Curious about

AI safety and the AGI/ASI question. I'm not deep in the research, but it has kept my attention for a long time.

And outside of code:

- 🏴‍☠️ I love One Piece, and I enjoy meeting people who watch it too 😃. Apart from that, The Sopranos and Mr. Robot are among my favorites
- 📷 I used to shoot street photography, check out my channel: [@povcemm](https://www.youtube.com/@povcemm)
- 🏐 Currently trying to learn how to spike in volleyball 😄
- 🪂 Did slope paragliding back in university

## ✍️ Writing

I write about what I learn on [Medium](https://medium.com/@cemyilmaz463).

## 🛠️ Tech

- **AI Engineering:** LLMs, RAG pipelines, chunking strategies, embeddings, hybrid search, reranking, evals with Recall@k, MRR and LLM-as-a-judge, AI agents, MCP, tool/function calling, context management, Claude / Claude Code, GitHub Copilot, Ollama, Vector DB
- **Backend:** REST, Python, FastAPI, TypeScript, Node.js, SQL, PostgreSQL, Firebase
- **DevOps and CI/CD:** Docker, Docker Compose, Kubernetes, Fastlane, Jenkins, GitHub Actions, Git, App Store Connect, Elasticsearch, Firebase Crashlytics, Remote Config
- **iOS / Mobile:** Swift, SwiftUI, UIKit, Concurrency, MVVM, VIPER, SPM, CoreLocation, Instruments, Xcode Cloud, Flutter, Unit Tests

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://linkedin.com/in/cemyilmazzz" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" height="30" width="40" /></a>
<a href="https://medium.com/@cemyilmaz463" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/medium.svg" alt="Medium" height="30" width="40" /></a>
<a href="https://www.hackerrank.com/CemTitor" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/hackerrank.svg" alt="HackerRank" height="30" width="40" /></a>
</p>

📫 cemyilmaz463@gmail.com
