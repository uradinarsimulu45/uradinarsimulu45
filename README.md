<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,100:7c3aed&height=200&section=header&text=Uradi%20Narsimulu&fontSize=50&fontColor=ffffff&fontFamily=Playfair+Display" width="100%"/>
<br/>

<img src="https://img.shields.io/badge/B.Tech%20CSE-AI%20%26%20ML%20Focus-4c1d95?style=flat-square&logo=bookstack&logoColor=white"/>
<img src="https://img.shields.io/badge/Siddhartha%20Institute%20of%20Technology%20and%20Sciences-5b21b6?style=flat-square&logo=academia&logoColor=white"/>
<img src="https://img.shields.io/badge/Location-Hyderabad%2C%20India-6d28d9?style=flat-square&logo=googlemaps&logoColor=white"/>

<br/><br/>

<a href="https://linkedin.com/in/uradi-narsimulu45"><img src="https://img.shields.io/badge/LinkedIn-Connect-4338ca?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:uradinarsimulu45@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-6d28d9?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/uradinarsimulu45"><img src="https://img.shields.io/badge/GitHub-Follow-1e1b4b?style=for-the-badge&logo=github&logoColor=white"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=uradinarsimulu45&color=7c3aed&style=flat-square&label=Profile+Views"/>
<a href="https://github.com/uradinarsimulu45?tab=followers"><img src="https://img.shields.io/github/followers/uradinarsimulu45?style=flat-square&color=6d28d9&labelColor=1e1b4b&label=Followers"/></a>

</div>

---

## About

I am an **AI & Machine Learning engineer in training**, pursuing a B.Tech in Computer Science and Engineering (CGPA 8.2/10.0) at Siddhartha Institute of Technology and Sciences, Hyderabad.

My work focuses on **applied machine learning**, **privacy-preserving AI**, and **agentic AI**. I build predictive models, deep learning systems, federated learning pipelines, and retrieval-augmented generation applications, and I deploy them as working apps people can try.

- **Machine Learning** — Classical models for recommendation and risk prediction with Scikit-Learn and XGBoost
- **Deep Learning** — Medical imaging with TensorFlow, Keras, PyTorch, MONAI, and MobileNetV2
- **Federated Learning** — Privacy-preserving training across simulated hospitals with Flower, TLS, encryption, and differential privacy
- **Agentic AI / RAG** — Document understanding with LangGraph, embeddings, and vector search
- **Deployment** — Interactive Streamlit apps and FastAPI backends

**Open To:** Software Developer roles · Python Developer roles · AI/ML Engineer internships

---

## Tech Stack

<div align="center">

### Languages & Databases
<img src="https://skillicons.dev/icons?i=python,js,mysql&theme=dark" />

### AI, Data & ML
<img src="https://skillicons.dev/icons?i=sklearn,tensorflow,pytorch,opencv,pandas,numpy&theme=dark" />
<br/>
<img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/>
<img src="https://img.shields.io/badge/MONAI-5b21b6?style=flat-square"/>
<img src="https://img.shields.io/badge/XGBoost-5b21b6?style=flat-square"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-6d28d9?style=flat-square"/>
<img src="https://img.shields.io/badge/FAISS-4c1d95?style=flat-square&logo=meta&logoColor=white"/>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square"/>

### Federated Learning & Privacy
<img src="https://img.shields.io/badge/Flower-FedAvg-6d28d9?style=flat-square"/>
<img src="https://img.shields.io/badge/TenSEAL-CKKS-4c1d95?style=flat-square"/>
<img src="https://img.shields.io/badge/Differential%20Privacy-5b21b6?style=flat-square"/>
<img src="https://img.shields.io/badge/gRPC-TLS-4338ca?style=flat-square"/>

### Backend & Apps
<img src="https://skillicons.dev/icons?i=fastapi,react,vite&theme=dark" />
<br/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>

### Tooling
<img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark" />

</div>

---

## AI / ML Focus Areas

| Domain | Hands-on work |
|:--|:--|
| **Federated Learning** | FedMed: 3D U-Net trained across three simulated hospitals with Flower FedAvg, TLS, weight encryption, and differential privacy |
| **Retrieval-Augmented Generation** | OmniBrain: PDF processing, chunking, embeddings, and semantic search with FAISS |
| **Agentic Workflows** | LangGraph-based orchestration of retrieval and answer generation |
| **Deep Learning** | MobileNetV2 transfer learning for MRI tumor classification; 3D U-Net segmentation with MONAI |
| **Classical ML** | Random Forest fertilizer recommendation; Logistic Regression vs XGBoost for credit risk |
| **Computer Vision** | Image preprocessing with OpenCV for medical imaging |
| **Model Deployment** | Streamlit apps for real-time prediction |

---

## Featured Projects

<details open>
<summary><b>FedMed — Federated Learning for Brain Tumor Segmentation</b></summary>

<br/>

A privacy-preserving system that trains a **3D brain tumor segmentation model with federated learning**. Three simulated hospitals each train on their own private MRI scans, and only model weights are shared with the central server, so the scans never leave a hospital.

| Attribute | Details |
|:--|:--|
| **Stack** | Python · PyTorch · MONAI · Flower · FastAPI · React · Vite · Recharts · Streamlit |
| **Task** | 3D segmentation from 4 MRI modalities (FLAIR, T1, T1gd, T2) into whole tumor, tumor core, and enhancing tumor |
| **Federated setup** | 3 simulated hospitals, each training a 3D U-Net locally; server aggregates weights with FedAvg |
| **Security & privacy** | gRPC with TLS, optional CKKS homomorphic encryption of weights (TenSEAL), differential privacy (clipping and Gaussian noise) |
| **Data** | Medical Segmentation Decathlon Task01 BrainTumour (BraTS-derived) |
| **Results** | Federated mean Dice 0.237 vs 0.329 for the centralized baseline (about 72%); training continued when one hospital dropped out |
| **Scale** | Small CPU-scale demo (60 cases, 64³ patches), so Dice is below published BraTS results |
| **Dashboard** | React live-metrics dashboard over FastAPI WebSocket |
| **Repository** | [fedmed](https://github.com/uradinarsimulu45/fedmed) |
| **Live Demo** | [fedmed.streamlit.app](https://fedmed.streamlit.app/) |


</details>

<details>
<summary><b>OmniBrain — Agentic Multi-Modal RAG</b></summary>

<br/>

An **agentic, multi-modal Retrieval-Augmented Generation** system built to understand and answer questions from complex documents containing text, images, and tables.

| Attribute | Details |
|:--|:--|
| **Stack** | Python · FastAPI · LangChain · LangGraph · FAISS · Qdrant · PyMuPDF |
| **Pipeline** | PDF upload → chunking → Sentence Transformers embeddings → semantic search → LLM answer |
| **Multi-modal** | PDF image extraction; designed for text, image, and table understanding |
| **Orchestration** | Agent-based workflow with LangGraph |
| **Roadmap** | Text-to-SQL agent and Vision agent |
| **Repository** | [OmniBrain1](https://github.com/uradinarsimulu45/OmniBrain1) |
| **Live Demo** | [omnibrain1.streamlit.app](https://omnibrain1.streamlit.app/) |

</details>

<details>
<summary><b>AI-Based Brain Tumor Detection</b></summary>

<br/>

A deep learning system that classifies brain MRI scans as **tumor or no-tumor**, deployed as a web app for real-time prediction.

| Attribute | Details |
|:--|:--|
| **Stack** | Python · TensorFlow · Keras · MobileNetV2 · OpenCV · Streamlit |
| **Model** | MobileNetV2-based binary image classifier |
| **Performance** | 85% accuracy on the test set |
| **Interface** | Streamlit app with image upload and instant prediction |
| **Repository** | [AI_Based_Brain_Tumor_Detection](https://github.com/uradinarsimulu45/AI_Based_Brain_Tumor_Detection) |
| **Live Demo** | [ai-based-brain-tumor-detection.streamlit.app](https://ai-based-brain-tumor-detection.streamlit.app) |

</details>

<details>
<summary><b>Fertilizer Recommendation Engine</b></summary>

<br/>

A machine learning system that recommends a suitable fertilizer from **crop and soil parameters**.

| Attribute | Details |
|:--|:--|
| **Stack** | Python · Pandas · NumPy · Scikit-Learn · Streamlit |
| **Model** | Decision Tree / Random Forest classifier |
| **Performance** | 95% accuracy on the test dataset |
| **Interface** | Streamlit web app |
| **Repository** | [FertilizerRecommender](https://github.com/uradinarsimulu45/FertilizerRecommender) |
| **Live Demo** | [ferti-recommend.streamlit.app](https://ferti-recommend.streamlit.app/) |

</details>

<details>
<summary><b>Credit Risk Prediction</b></summary>

<br/>

A machine learning platform that predicts **credit risk** by training and comparing two models.

| Attribute | Details |
|:--|:--|
| **Stack** | Python · Scikit-Learn · XGBoost · Pandas · Streamlit |
| **Models** | Logistic Regression and XGBoost, compared |
| **Interface** | Streamlit web app for risk assessment |
| **Repository** | [credit-risk-platform](https://github.com/uradinarsimulu45/credit-risk-platform) |
| **Live Demo** | [credit-risk-platform1.streamlit.app](https://credit-risk-platform1.streamlit.app/) |

</details>

---

## Certifications & Achievements

<div align="center">

| Recognition | Details |
|:--|:--|
| **Generative AI Foundations** | Certificate from UpGrad, in collaboration with Microsoft |
| **Python Programming** | Certification from SVNAPRO |
| **Machine Learning Project** | Certification from SVNAPRO |
| **National Level Hackathon** | Participant, Web Development Using AI Tools |
| **Code League** | Participant, coding competition at SITS |

</div>

---

## GitHub Analytics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=uradinarsimulu45&show_icons=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=8b5cf6&text_color=c9d1d9&ring_color=7c3aed&count_private=true"/>
<img height="180" src="https://streak-stats.demolab.com?user=uradinarsimulu45&hide_border=true&background=0d1117&ring=7c3aed&fire=a78bfa&currStreakLabel=a78bfa&sideLabels=c4b5fd&dates=8b949e&stroke=4c1d95&currStreakNum=ffffff&sideNums=ffffff"/>

<br/>

<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=uradinarsimulu45&layout=compact&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9"/>

</div>

---

## Current Focus

```yaml
learning:
  - Data Structures & Algorithms
  - System Design
  - Agentic AI Architectures

building:
  - FedMed: privacy-preserving federated learning for medical imaging
  - OmniBrain: agentic multi-modal RAG system

open_to:
  - Software Developer roles
  - Python Developer roles
  - AI / ML Engineering internships
```

---

## Connect

<div align="center">

<a href="mailto:uradinarsimulu45@gmail.com"><img src="https://img.shields.io/badge/Gmail-uradinarsimulu45%40gmail.com-6d28d9?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://linkedin.com/in/uradi-narsimulu45"><img src="https://img.shields.io/badge/LinkedIn-Uradi%20Narsimulu-4338ca?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/uradinarsimulu45"><img src="https://img.shields.io/badge/GitHub-uradinarsimulu45-1e1b4b?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

---

<div align="center">

*"Building intelligent systems, one project at a time."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:4c1d95,100:1e1b4b&height=120&section=footer" width="100%"/>

</div>
