# Hello World! I'm Omar Abdelrahman 👋

<p align="center">
  <a href="https://www.linkedin.com/in/omar-abdelrahman-618872238">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/omarabdelrahman19">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

## 📖 About Me
- 🎓 Software Engineering Undergraduate @ **Egyptian Chinese University in Cairo (ECU) (2024–2029)**
- 💼 Ex-Software Development Intern @ **ECG Engineering Consultants Group** (`C#`, `WPF`, `Entity Framework`, `T-SQL`)
- 🔭 Focused on building **end-to-end systems** across **Data Analytics**, **Computer Vision**, and **Security-Hardened Offline Applications**
- 🌱 Currently researching **Carbon-Aware Software Scheduling** (`LightGBM` forecasting on UK National Grid ESO Carbon Intensity API) and pursuing a **CCNA-track Network Diploma**
- 📜 Certified **Green Software Practitioner** (Green Software Foundation) • **Data Analysis Using AI** (Orange Digital Center × Instant) • **IELTS Band 7.0**
- 📫 Connect with me on **[LinkedIn](https://www.linkedin.com/in/omar-abdelrahman-618872238)**

---

### 💻 Skills & Technologies

<p align="left">
  <strong>Languages:</strong><br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="T-SQL"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

<p align="left">
  <strong>Frameworks &amp; Databases:</strong><br/>
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8"/>
  <img src="https://img.shields.io/badge/WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="WPF"/>
  <img src="https://img.shields.io/badge/Entity_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="Entity Framework"/>
  <img src="https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="Microsoft SQL Server"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
</p>

<p align="left">
  <strong>Data, ML &amp; Engineering Tools:</strong><br/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=yolo&logoColor=white" alt="YOLO"/>
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge&logo=python&logoColor=white" alt="LightGBM"/>
  <img src="https://img.shields.io/badge/UMAP-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="UMAP"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

---

### 🚀 Featured Projects

#### 🚗 [Roadway Vision Audit — Vehicle Detection, Tracking & Speed Estimation](https://github.com/omarabdelrahman19/Vehicle-Detection-Counting)
An offline computer vision auditing workbench for multi-object vehicle detection, line-crossing counting, and speed estimation.
* **Key Highlights:** Trained `YOLO26n` from scratch on **72,273 UA-DETRAC** vehicle instances with a sequence-level split to prevent frame leakage (**80.4% mAP@50**, **92.3% precision**, **72.4% recall**, **63.4% mAP@50-95**).
* **Engineering & Security:** `ByteTrack` persistent-ID counting, EMA-smoothed speed estimation (`km/h`), Vega-Lite charts, SHA-256 model verification, magic-byte validation, decompression-bomb guards, and CSV formula-injection sanitization.
* **Tech Stack:** Python, YOLO26n, ByteTrack, Streamlit, Vega-Lite.

---

#### ⚽ [Football Twin — Tactical Scouting & Player Similarity Interface](https://github.com/omarabdelrahman19/football-twin)
A zero-backend football scouting dashboard that ranks tactical player replacements via live weighted cosine similarity.
* **Key Highlights:** Offline Python pipeline aggregating **StatsBomb Open Data** across 6 modern tournaments with **Raw vs. PAdj** possession adjustments, 18-zone pitch heatmaps, and 2D cosine `UMAP` clustering.
* **Engineering & Security:** Strict Content Security Policy (`default-src 'self'`), zero external CDNs/libraries, safe DOM APIs (zero `innerHTML`), and formula-safe CSV brief exports.
* **Tech Stack:** Python, scikit-learn, UMAP, Vanilla JavaScript, HTML5/CSS3.

---

#### 🔐 Overture — Offline Encrypted Film Diary
An offline desktop film-logging application hosting a modern web interface inside a hardened `.NET 8` desktop shell.
* **Key Highlights:** Local-first privacy architecture hosting an HTML/CSS/JS UI inside a `C#/.NET 8` WPF `WebView2` container.
* **Security Architecture:** Protected with **AES-256-GCM** encryption and **PBKDF2 (600,000 iterations)**, auto-lock, brute-force lockout, and blocked external requests, DNS lookups, and WebRTC.
* **Tech Stack:** C#, .NET 8, WPF, WebView2, JavaScript.

---

#### 🌱 Carbon-Aware Software Scheduling *(Green Software Research)*
Ongoing research building `LightGBM` forecasting models on **UK National Grid ESO Carbon Intensity API** data to predict grid carbon intensity and schedule flexible workloads into lower-carbon windows.
* **Tech Stack:** Python, LightGBM, Time-Series Forecasting, Green Software Engineering.
