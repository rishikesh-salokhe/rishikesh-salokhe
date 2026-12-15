# Hi, I'm Rushikesh 👋
 
I build applied AI and machine learning projects end to end: from training and evaluating models to shipping them as working web apps. Below are six projects, each in its own repository.
 
[LinkedIn](https://www.linkedin.com/in/rushikesh-salokhe-b73143282) · [salokherushikesh171@gmail.com](mailto:salokherushikesh171@gmail.com)
 
## Projects
 
| Project | What it does | Built with | Try it |
|---|---|---|---|
| **[DocuMind](https://github.com/rishikesh-salokhe/rag-document-qa)** | Ask questions about an uploaded PDF; answers come from the document (RAG) | OpenAI embeddings and gpt-4o-mini, Chroma, FastAPI, Next.js | [Live demo](https://rag-document-qa-tan.vercel.app) |
| **[LoRA Emotion Classifier](https://github.com/rishikesh-salokhe/lora-emotion-classifier)** | Labels a sentence as sadness, joy, love, anger, fear or surprise. DistilBERT fine-tuned with LoRA (about 1% of parameters trained, 78.7% validation accuracy) | PEFT, PyTorch, FastAPI, Next.js | [Live demo](https://lora-emotion-classifier.vercel.app) |
| **[Toolmate](https://github.com/rishikesh-salokhe/langgraph-react-agent)** | Chat agent that chooses among 25 tools (search, maths, converters, dev tools) and shows which it used | LangGraph, gpt-4o-mini, Tavily, FastAPI, Next.js | [Live demo](https://langgraph-react-agent-phi.vercel.app) |
| **[YOLOv8 Object Detection](https://github.com/rishikesh-salokhe/yolov8-object-detection)** | Upload a photo and get labelled boxes for about 600 kinds of objects (Open Images V7) | Ultralytics YOLOv8, PyTorch, FastAPI, Next.js | [Live demo](https://yolov8-object-detection.vercel.app) |
| **[Fine-Tuning Strategy Comparison](https://github.com/rishikesh-salokhe/distilbert-finetuning-mlflow)** | Frozen backbone vs LoRA vs full fine-tuning of DistilBERT on SST-2, tracked in MLflow. LoRA was best in two runs (87.2% on a T4 GPU) | PyTorch, PEFT, MLflow | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rishikesh-salokhe/distilbert-finetuning-mlflow/blob/main/notebooks/distilbert-finetuning-mlflow.ipynb) |
| **[Fraud Detection with XGBoost](https://github.com/rishikesh-salokhe/fraud-detection-xgboost)** | Finds rare fraud (0.17% of 285k transactions) using PR-AUC, tuned XGBoost and a cost-based threshold: 83 of 98 test frauds caught with 11 false alarms | XGBoost, scikit-learn | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rishikesh-salokhe/fraud-detection-xgboost/blob/main/NOTEBOOK_PATH.ipynb) |
 
The live demos need an access code because each request uses paid compute. Message me for it. The backends run on Google Cloud Run and sleep when idle, so the first request can take a little longer.
 
## What I work with
 
**Models and methods:** RAG, LLM agents (LangGraph), fine-tuning with LoRA, computer vision (YOLO), gradient boosting, imbalanced classification, experiment tracking (MLflow)
 
**Tools:** Python, PyTorch, Hugging Face Transformers and PEFT, scikit-learn, XGBoost, FastAPI, Next.js, Docker
 
**Deployment:** Google Cloud Run, Vercel, GitHub, Google Colab
 
## How I work
 
- I report numbers I measured and say what the evaluation can and cannot show (for example, small test sets and noise between runs).
- I keep secrets out of repositories and protect public demos with access codes, restricted origins and instance limits.
 
