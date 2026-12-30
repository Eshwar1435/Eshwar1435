<div align="center">

# Eshwar Nomula

**Full-stack developer · Applied machine learning**

B.Tech in Computer Science & Engineering (AI & ML)  
SR University, Warangal · Class of 2027 · CGPA **8.8/10**

[LinkedIn](https://www.linkedin.com/in/nomulaeshwar/)  ·  [Email](mailto:eshwarnomula14@gmail.com)  ·  [LeetCode](https://leetcode.com/u/Eshwar_Nomula/)  ·  [Live project](https://pantry-pal-sigma-seven.vercel.app/)

</div>

---

I build web applications with **React, Node.js, and Python**. I especially enjoy the parts where backend decisions shape what users can do. In PantryPal, that meant deciding who could invite or remove a member. In RepairFlow AI, it meant making sure two customers couldn't book the same technician at the same time.

I'm looking for **software engineering and applied ML internships**. I'm also building **RepoLens**, a tool to help developers find their way around unfamiliar repositories. I've started with the Python backend.

## Selected projects

### PantryPal  ·  Shared inventory management

[Source code](https://github.com/Eshwar1435/PantryPal)  ·  [Try the live app](https://pantry-pal-sigma-seven.vercel.app/)

A team project for households that share groceries. Members can track stock as it changes and receive inventory alerts.

- **My contribution** was the pantry and membership workflow. I designed MongoDB schemas, wrote REST endpoints, and connected them to React so owners could find users by email and manage access.
- **How we handled concurrent updates** — Our team used atomic MongoDB updates for stock changes and multi-document transactions for ownership transfers. Socket.IO kept connected clients in sync.

`React` `Node.js` `Express` `MongoDB` `JWT` `Socket.IO`

### RepairFlow AI  ·  Technician scheduling

[Source code](https://github.com/Eshwar1435/repairflow-ai)

What happens when a customer cancels a repair visit and someone on the waiting list wants the same slot?

I used Gemini to extract details from customer replies, including cancellations in Hindi. The scheduler checks availability, and PostgreSQL enforces booking constraints. I tested both sides of a cancellation — rejecting a second booking while the slot is occupied and allowing reassignment once it's free.

`Python` `Gemini API` `PostgreSQL` `MongoDB` `LangSmith`

### CreditPathAI  ·  Loan risk prediction

[Source code](https://github.com/Eshwar1435/loan_risk)

During my Infosys Springboard internship, I built a React interface for exploring loan risk predictions. I connected it to a Flask API that runs model inference and returns results for visualization.

I trained and evaluated XGBoost and LightGBM pipelines on **100,000+ financial records**, achieving a **ROC-AUC of 0.927**.

`Python` `XGBoost` `LightGBM` `Flask` `React`

### Fake News Detector  ·  Natural language processing

[Source code](https://github.com/Eshwar1435/fake_news_detection)

I combined LIAR, FakeNewsNet, and FEVER into a dataset with **40,000+ training examples**. Each source used different labels, so I mapped them to a common classification scheme before splitting the data and comparing BERT, DistilBERT, and RoBERTa.

The best results reached **83.5% accuracy** and **0.836 F1**. I served the classifier through FastAPI and built a React interface that shows the predicted label and confidence score.

`PyTorch` `Transformers` `FastAPI` `React`

## Experience

| Organization | Role | Period |
| :--- | :--- | :--- |
| **QuntamNique** | Full Stack Developer Intern | Aug 2026 – Present |
| **Infosys Springboard** | Machine Learning & Full Stack Developer Intern | Nov 2025 – Jan 2026 |
| **SR University** | Research Intern | Apr – Sep 2025 |

## Research & publications

During my research internship at SR University, I worked on two medical image classification problems. Both papers were published by IEEE.

**[Alzheimer’s stage classification from brain MRI ↗](https://ieeexplore.ieee.org/document/11375940)** · ICERECT 2025  
I fine-tuned VGG19 using transfer learning and data augmentation. The model achieved **98.95% accuracy** on the study dataset.

**[Skin lesion classification with InceptionV3 ↗](https://ieeexplore.ieee.org/document/11500667)** · ICSCSS 2025  
I trained a classifier to distinguish benign and malignant lesions using **17,000+ dermoscopic images**. It achieved **73.99% validation accuracy**.

## Technical toolkit

| Area | Technologies |
| :--- | :--- |
| Languages | Python, Java, JavaScript, SQL |
| Frontend | React, Hooks, Context API, HTML, CSS |
| Backend | Node.js, Express, Flask, FastAPI, REST APIs, Socket.IO |
| Databases | PostgreSQL, MongoDB, Mongoose, MySQL |
| Machine learning | PyTorch, TensorFlow, Keras, scikit-learn, Transformers |
| Development | Git, GitHub, Postman, VS Code |

---

**Interested in my work?** Reach me at [eshwarnomula14@gmail.com](mailto:eshwarnomula14@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/nomulaeshwar/).
