# Khanison Trisat (คณิศร ตรีศาสตร์)

Recent Artificial Intelligence graduate from Khon Kaen University with project experience in LLM/RAG and computer vision. Looking for an entry-level AI/ML Engineer role to apply end-to-end skills in a production environment. I earned a Bachelor of Science (Artificial Intelligence) from the College of Computing, Khon Kaen University (2023–2026). Most of my projects were built for real users, not just for a grade.

Email: t.khanison04@gmail.com · Portfolio: [khanison-portfolio.vercel.app](https://khanison-portfolio.vercel.app)

## What I can do

- Build a RAG chatbot end to end: PDF ingestion, chunking, embeddings in Supabase, retrieval, an LLM answer, and a FastAPI backend with login and rate limiting.
- Turn images and video into predictions: MediaPipe and a time-series model for live cameras, plus YOLOv8n and MobileNetV3 for seed images.
- Ship a model as a working product: Python backend, React or Next.js frontend, Docker, deployed on Vercel, Railway, Render or Cloudflare.
- Work with Thai and English text: PyThaiNLP, E5 retrieval, intent classification, WangchanBERTa sentiment, chatbots on LINE.

## Projects

**Fall Detection System (Capstone Project)** · Nov 2025 – Oct 2026
Watches CCTV video and alerts staff as soon as an elderly resident falls. Built a fall-detection pipeline that extracts body pose keypoints with MediaPipe and classifies the movement sequence with a time-series model, trained on 7,178 videos (Kaggle + Le2i, 70/15/15 split by video): 97% accuracy, 98% precision, 98% recall. Developed solo and deployed on 4 CCTV cameras at an elderly care home (14.5 FPS), running as a desktop app with real-time email and LINE alerts.

**Sila Municipality Chatbot (LLM / RAG)** · [live site](https://front-end-chat-bot-sigma.vercel.app) · [backend](https://github.com/KNS47/BackEnd_ChatBot) · [frontend](https://github.com/KNS47/FrontEnd_ChatBot) · Jan – Feb 2026
Built a RAG chatbot that answers residents' questions from 100 municipal documents (OCR, Supabase, Gemini). Staff upload PDFs; the system reads them (with OCR), stores them in Supabase, and Gemini answers from the matching passages. Has an admin page with usage stats. ~1.7 s per answer, tested by 30–35 real users.

**Rice Seed Screening Web App (YOLOv8n, MobileNetV3)** · [live site](https://rice-screening.vercel.app) · [code](https://github.com/KNS19/rice-seed-screening) · Jan – Feb 2025
Finds each rice grain in a photo and tells its variety (RD6 or Hom Mali 105) and whether it is good or defective. YOLOv8n finds the grains and MobileNetV3 classifies them: 93.6% variety and 88.6% condition accuracy on 140 held-out test images. Works in the browser with photo, video or the live camera. Built the models, backend and web app in a team of 11.

**Sun Ha Eat: LINE Chatbot & KKU Food Map (RAG)** · [add on LINE](https://line.me/R/ti/p/@182muaey) · Aug – Oct 2024
Built a LINE chatbot that recommends restaurants around KKU from Thai questions, using RAG over 107 shops (Gemini + pgvector). Get shop cards with a navigation button, and open a map page in LINE that highlights suggested shops. FastAPI backend on Railway.

**Portfolio site with an AI assistant** · [live site](https://khanison-portfolio.vercel.app) · [code](https://github.com/KNS19/portfolio) · [model](https://huggingface.co/KhanisonKNS/portfolio-intent)
My portfolio with a chat that answers recruiters' questions about my work in Thai or English. A small model I fine-tuned (multilingual-e5-small, 95% accuracy) works out what the question is about, the site pulls only that part of my profile, and one Gemini call writes the answer. React + Three.js, FastAPI on Vercel.

**FoodAroundTH** · [live site](https://foodaroundth-web.peejea78.workers.dev)
A map of restaurants across Thailand with a Thai/English chat that finds places for you. The chat works out what you want (an intent classifier trained on 1,900 examples), searches with E5, reads review sentiment with WangchanBERTa, and replies with Gemini.

## Technical Skills

- Programming Languages: Python, SQL, JavaScript
- Data: NumPy, pandas, data preprocessing and analysis
- Machine learning: time-series modeling, scikit-learn, transfer learning
- Deep learning and computer vision: PyTorch, TensorFlow/Keras, object detection, image classification, pose estimation, OpenCV, OCR
- NLP and generative AI: LLMs, RAG, LangChain, Hugging Face, Gemini API, embedding models
- APIs & Databases: FastAPI, Flask, REST APIs, PostgreSQL, Supabase
- DevOps & Deployment: Docker, Git, GitHub Actions, Vercel, Railway, Cloudflare, LINE Messaging API and LIFF

## Experience

Teaching Assistant (TA), Workshop III, KKU (Jun – Oct 2026). Supported 56 students in an applied AI course, guiding model development, debugging, and deployment of their projects.
