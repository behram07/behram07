<div align="center">
  <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExeGMxajJ3eXlsb3MxZDJmZ2twN29mc3NvOTQ4eXdnOTBvb3doNjNtcyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/1iNIkQBAwEkUuTpikf/giphy.gif" width="100"/>
  <h1>Hi, I'm Behram Erol 👋</h1>
  <h3>Applied Computer Science Student | Cloud & Backend Development | Machine Learning</h3>
</div>

---

📍 Kaiserslautern, Germany

---

## About

I study Applied Computer Science with a focus on cloud-native software engineering, data analysis and AI. Alongside my studies I build web and mobile apps in small teams and occasionally as freelance work. I like practical problems and shipping things that work.

Long-term, I want to build intelligent systems: a solid cloud and backend foundation combined with machine learning, with a particular interest in software for autonomous systems such as robots.

---

## Projects

**CrisisTrace – Cassini Hackathon 2026**
Agentic-AI concept for planning safe relief routes after disasters, based on Copernicus data and OpenStreetMap (scenario: Ahr valley flood 2021). My role: UI/UX for crisis teams (source, freshness and confidence per planning step, human approve/reject) and a working demo agent.

**Yolluk – Road trip planner for Europe ↔ Türkiye (in development)**
Native iOS (Swift) and Android (Kotlin) app for drivers planning long trips between Europe and Türkiye. Route planning with Mapbox, trip cost estimates (fuel, tolls and vignettes per country, comparison with flying), weather information via OpenWeather, and a topic-restricted AI assistant (Gemini, called through Firebase Cloud Functions). Backend on Firebase (Firestore, Cloud Functions). I build the whole app end to end: UI, data, backend and AI integration.

**Machine Health & Anomaly Detection Platform (university project, Cloud Native Software Engineering, in progress)**
Cloud-native system that replays real pump sensor data (SKAB dataset) as a live stream, detects anomalies with threshold and trend rules, and automatically creates maintenance records. Three Spring Boot services communicating via Google Cloud Pub/Sub, PostgreSQL storage, live charts in Grafana, REST API for maintenance records. Same container images run locally (Docker Compose) and on Google Cloud (Cloud Run, Cloud SQL), with CI/CD via GitHub Actions.

**[Audio Deepfake Detection](https://github.com/behram07/audio-deepfake-detection) (university coursework, 2026)**
Practical part of a coursework paper on deepfakes in IT security. Distinguishes authentic from synthetic speech with classical machine learning on the ASVspoof 2019 LA dataset (600 recordings). Feature extraction with librosa (MFCCs, spectral and pitch features), statistical analysis (Mann-Whitney U), and a comparison of Logistic Regression, SVM and Random Forest with 5-fold stratified cross-validation. The SVM reached 92.7% cross-validation accuracy and 95% on a held-out test set of 120 recordings. Limitations (small subset, no speaker-independent split) are documented in the repo.

**Visual Data Analysis & Data Mining (university project)**
Analysis and purchase prediction on the UCI Online Shoppers Purchasing Intention dataset (12,330 website sessions, about 16% purchases) in R. Exploratory analysis with hypothesis tests, then logistic regression, decision tree, kNN and Random Forest compared with 5-fold cross-validation (Random Forest: test AUC of about 0.93). Handles the class imbalance with AUC and a cross-validated cutoff. Feature selection (Random Forest importance, RFE, forward selection) and explainability with permutation importance, PDP/ICE and SHAP. The notebooks also point out that PageValues may leak information about the purchase.

---

## Tech Stack

| | |
|---|---|
| **Languages** | Python, Java, Kotlin, Swift, C++, F#, R, SQL |
| **Web** | HTML5, CSS3, PHP |
| **Backend** | Spring Boot, JDBC, REST APIs, Firebase (Firestore, Cloud Functions), Google Cloud Pub/Sub |
| **Databases** | MySQL, PostgreSQL, Oracle SQL |
| **Data Science & ML** | scikit-learn, Pandas, NumPy, SciPy, librosa |
| **Tools & Cloud** | Git/GitHub, GitHub Actions, Docker, Google Cloud (Cloud Run), Grafana |
| **Learning** | Kubernetes, AWS, PyTorch, OpenCV |

---

## 🌐 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/behramerol/)
[![X (Twitter)](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Behram_erl)
