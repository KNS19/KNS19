# Khanison Trisat (คณิศร ตรีศาสตร์)

AI and ML engineer from Thailand, looking for an AI or ML engineering role. I studied Artificial Intelligence at the College of Computing, Khon Kaen University (2023–2026). Most of my projects were built for real users, not just for a grade.

Email: t.khanison04@gmail.com · Portfolio: [khanison-portfolio.vercel.app](https://khanison-portfolio.vercel.app)

## What I can do

- Build a RAG chatbot end to end: PDF ingestion, chunking, embeddings in Supabase, retrieval, an LLM answer, and a FastAPI backend with login and rate limiting.
- Turn images and video into predictions: pose extraction with MediaPipe plus a time-series model on live cameras, and YOLOv8 + ResNet for seed images.
- Ship a model as a working product: Python backend, React or Next.js frontend, Docker, deployed on Vercel, Railway, Render or Cloudflare.
- Work with Thai and English text: PyThaiNLP, E5 retrieval, intent classification, WangchanBERTa sentiment, chatbots on LINE.

## Projects

**Fall detection for an elderly care home** (senior project) · Nov 2025 – Oct 2026
MediaPipe extracts body pose from camera video and a time-series model decides whether someone has fallen (97% accuracy, 0.98 recall, 0.97 F1). I built it as a Python desktop app; it runs on four CCTV cameras at an elderly care home and sends email and LINE alerts.

**Sila Municipality chatbot** · [live site](https://front-end-chat-bot-sigma.vercel.app) · [backend](https://github.com/KNS47/BackEnd_ChatBot) · [frontend](https://github.com/KNS47/FrontEnd_ChatBot) · Jan – Feb 2026
Answers residents' questions about the municipality. Staff upload PDFs, the backend embeds them into Supabase, and Gemini answers from the passages it finds. There is an admin page with usage stats. FastAPI, Supabase, Gemini, Vercel.

**Sun Ha Eat: LINE chatbot and KKU food map** · [code](https://github.com/KNS19/sunhaeat-line-bot) · [add on LINE](https://line.me/R/ti/p/@182muaey) · Aug – Oct 2024
A LINE chatbot that recommends restaurants around Khon Kaen University from Thai questions, using RAG (Gemini + Postgres/pgvector). It replies with shop cards and a navigate button, and a LIFF web app shows a KKU map that highlights the recommended shops. FastAPI, Neon, Railway.

**Rice seed screening web app** · [live site](https://rice-screening.vercel.app) · [code](https://github.com/KNS19/rice-seed-screening) · Jan – Feb 2025
Finds each rice grain in a photo and tells its variety (RD6 or Hom Mali 105) and whether it is good or defective. YOLOv8n finds the grains and MobileNetV3 classifies them: 93.6% accuracy on variety and 88.6% on condition (140 test images). Works in the browser with photo, video or the live camera. Team project.

**Portfolio site with an AI assistant** · [live site](https://khanison-portfolio.vercel.app) · [code](https://github.com/KNS19/portfolio) · [model](https://huggingface.co/KhanisonKNS/portfolio-intent)
Answers recruiters' questions about my work in Thai or English. A `multilingual-e5-small` intent classifier I fine-tuned (95% on a held-out set) picks the topic, retrieval pulls only that part of my profile, and one Gemini call writes the answer. React + Three.js frontend, FastAPI on Vercel, classifier served as int8 ONNX on Render.

**FoodAroundTH** · [live site](https://foodaroundth-web.peejea78.workers.dev)
Restaurant finder for all of Thailand on a map: Next.js and MapLibre, a Hono API on Cloudflare Workers, Supabase/PostGIS for location queries. The Thai/English chat is in Python: E5 retrieval, an intent classifier trained on 1,900 examples, WangchanBERTa review sentiment, and Gemini for replies.

## Tools

- Programming: Python, SQL, JavaScript
- Data: NumPy, pandas, data preprocessing and analysis
- Machine learning and MLOps: scikit-learn, time-series modeling, transfer learning, MLflow, model evaluation
- Deep learning and computer vision: PyTorch, TensorFlow/Keras, CNN, ResNet, EfficientNet, YOLOv8, MediaPipe, OpenCV, OCR
- NLP and generative AI: LLMs, RAG, LangChain, Hugging Face, Gemini API, embedding models, WangchanBERTa, PyThaiNLP
- Backend and databases: FastAPI, Flask, REST APIs, PostgreSQL, Supabase, pgvector
- Deployment: Docker, Git, GitHub Actions, Railway, Vercel, Render, LINE Messaging API and LIFF

## Experience

Teaching assistant, Workshop III, KKU (Jun–Oct 2026). Helped about 56 students build AI models and put them into working apps.
