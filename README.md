
# 🛡️ AI-Powered Phishing Detection and Prevention Platform

An intelligent, machine-learning-based cybersecurity platform designed to detect, analyze, and prevent phishing attacks in real time.

The platform combines Machine Learning, Explainable AI, browser-based protection, and an LLM-powered security chatbot to help users identify malicious URLs and stay protected from online threats.

---

## 🚀 Key Features

### 🌐 1. Web-Based Security Dashboard
- Scan URLs manually through an interactive dashboard.
- Get instant phishing detection results.
- View detailed scan results and security indicators.
- Maintain awareness of potentially malicious websites.

### 🧩 2. Browser Extension
- Automatically analyzes websites while browsing.
- Detects suspicious URLs.
- Provides security warnings for potentially dangerous websites.
- Built using Chrome Extension Manifest V3.

### 🤖 3. Machine Learning-Based Detection
- Uses a trained Machine Learning classification model.
- Extracts 36 lexical and structural URL features.
- Classifies URLs into three categories:
  - 🟢 **SAFE** – No significant phishing indicators detected.
  - 🟡 **SUSPICIOUS** – Potentially suspicious URL characteristics.
  - 🔴 **PHISHING** – Strong indicators of a phishing attempt.

### 🔍 4. Explainable AI (XAI)
- Provides understandable reasons behind detection results.
- Highlights suspicious URL characteristics.
- Improves transparency and user trust.

### 💬 5. AI-Powered Security Chatbot
- Provides guidance about phishing attacks and online scams.
- Answers cybersecurity-related questions.
- Offers recommendations for protecting online accounts.
- Powered by Groq API and LLM technology.

---

## 🏗️ System Architecture

The platform follows a modular architecture consisting of a React frontend, FastAPI backend, machine learning engine, browser extension, and AI chatbot.

```text
             USER
              |
      +-------+-------+
      |               |
  Web Dashboard   Browser Extension
      |               |
      +-------+-------+
              |
          FastAPI
          Backend
              |
      +-------+--------+
      |       |        |
      ML     Explain   LLM
    Model      AI    Chatbot
      |       |        |
      +-------+--------+
              |
       Detection Results
              |
         User Response
```

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn, Pandas, NumPy |
| AI Chatbot | Groq API, LLM |
| Browser Extension | JavaScript, HTML, CSS |
| Extension Standard | Chrome Manifest V3 |
| API Communication | REST API |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
AI-Phishing-Detection-System/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── routes/
│   │   ├── services/
│   │   └── ...
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── extension/
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── popup.html
│   └── popup.js
│
├── ml_training/
│   ├── train.py
│   └── ...
│
├── Dataset/
│
├── README.md
└── .gitignore
```

*Note: The directory structure above is illustrative. Adjust it to match your actual project files.*

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/aditya091120/AI-Phishing-Detection-Extension.git

cd AI-Phishing-Detection-Extension
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**
```bash
.\venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables:

Create a `.env` file using `.env.example`:

```env
GROQ_API_KEY=your_groq_api_key
```

Start the FastAPI development server:

```bash
uvicorn app.main:app --reload
```

Backend will be available at:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### 4. Browser Extension Setup

1. Open Google Chrome or Microsoft Edge.
2. Navigate to `chrome://extensions/` in Chrome or `edge://extensions/` in Edge.
3. Enable **Developer Mode**.
4. Click **Load unpacked**.
5. Select the project's `extension/` directory.
6. The extension will now appear in your browser.

---

## 🧠 Machine Learning Pipeline

The machine learning component analyzes URLs using lexical and structural characteristics.

### Detection Workflow

1. URL Input – Receives a URL for analysis.
2. Feature Extraction – Extracts 36 relevant URL features.
3. Model Prediction – Passes extracted features to the trained ML model.
4. Classification – Predicts SAFE, SUSPICIOUS, or PHISHING.
5. Explainability – Identifies relevant indicators behind the prediction.
6. Result Generation – Returns the security assessment to the user.

### Model Training

To retrain the machine learning model:

Ensure the required dataset is available in the `Dataset/` directory.

Run:

```bash
python ml_training/train.py
```

*Run the training command from the project root. Ensure all required datasets and dependencies are available.*

---

## 🔌 API Overview

The backend exposes REST APIs for communication between the frontend, browser extension, and AI services.

| Endpoint | Method | Description |
|---|---|---|
| `/scan-url` | POST | Analyze a URL for phishing |
| `/chat` | POST | Interact with the security chatbot |

*Endpoint names are illustrative. Refer to the actual FastAPI routes for the complete API specification.*

---

## 🔐 Security Considerations

- API keys are stored in environment variables.
- Sensitive configuration files are excluded from version control.
- URL analysis uses extracted features instead of executing website scripts.
- Browser extension permissions should follow the principle of least privilege.
- Detection results should be treated as security indicators, not absolute guarantees.

---

## 🔮 Future Enhancements

- Real-time threat intelligence integration.
- Advanced phishing detection using deep learning.
- Improved browser protection and warning mechanisms.
- More detailed explainable AI visualizations.
- Continuous model improvement using updated datasets.
- Enhanced security analytics and reporting.

---

## 👨‍💻 Contributors

Developed as a Final Year Major Project.

**Team Members:**
- Aditya Raj Singh
- Bhumika Singh
- Harshil Varshney
- Krishna Gupta

**Institution:** Ajay Kumar Garg Engineering College (AKGEC), Ghaziabad

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📜 License

This project is developed for educational and research purposes.

---

<p align="center">
  <b>🛡️ Stay Alert. Stay Secure. Stop Phishing.</b>
</p>
