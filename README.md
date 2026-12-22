# 🔐 Phishing URL Detector

A simple web-based **Phishing URL Detector** designed to analyze website URLs and identify potentially suspicious or phishing links.

The application checks different URL characteristics and calculates a risk score to help users understand whether a URL may be unsafe.

## 🎯 Project Objective

The main objective of this project is to understand how phishing URLs can be identified by analyzing their structure and suspicious characteristics.

It helps users recognize potentially dangerous links before visiting them.

## ✨ Features

- **URL Analysis** – Allows users to enter a website URL for checking.
- **Risk Score** – Calculates a risk score based on suspicious URL characteristics.
- **Phishing Detection** – Identifies potentially suspicious URLs using predefined checks.
- **Detection Details** – Displays the reasons why a URL may be considered suspicious.
- **Simple Interface** – Beginner-friendly interface for entering and checking URLs.
- **Instant Results** – Displays the analysis results directly on the webpage.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layout |
| JavaScript | URL analysis and detection logic |

## 🔍 How It Works

1. Enter a website URL in the input field.
2. Click the **Check URL** button.
3. The application analyzes the URL.
4. Different checks are performed to identify suspicious characteristics.
5. A risk score is calculated.
6. The result and detection details are displayed.

## 🚩 Suspicious URL Characteristics

The detector uses predefined checks to identify characteristics such as:

- Missing or insecure HTTPS.
- Suspicious URL patterns.
- Unusual domain structures.
- Suspicious keywords.
- Excessive subdomains or unusual URL formatting.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### Step 2: Open the Project

Open the downloaded project folder in Visual Studio Code.

### Step 3: Run the Website

1. Open `index.html`.
2. Install the **Live Server** extension in VS Code.
3. Right-click on `index.html`.
4. Select **Open with Live Server**.

You can also open `index.html` directly in your browser.

## 📁 Project Structure

```text
Phishing-URL-Detector/
│
├── index.html
└── README.md
```

## 🧪 Example Testing

Try checking URLs with different characteristics:

- `https://google.com`
- `http://example.com`
- `http://secure-login-example.test`

Observe the risk score and detection details displayed by the application.

## ⚠️ Limitations

- This project uses predefined URL-based detection rules.
- It does not use a trained machine learning model.
- It does not verify whether a website is officially reported as malicious.
- A low risk score does not guarantee that a website is safe.
- A high risk score indicates suspicious characteristics, not confirmed phishing.

**Important:** Always verify website addresses carefully. Do not enter passwords or personal information on suspicious websites.

## 🔮 Future Enhancements

- Integrate machine learning for phishing URL classification.
- Connect to threat intelligence APIs.
- Add domain reputation checking.
- Improve detection accuracy.
- Add a database to store previously analyzed URLs.
- Develop a browser extension for real-time URL checking.

## 👨‍💻 Project Information

**Project Name:** Phishing URL Detector

**Domain:** Cybersecurity

**Project Type:** Beginner-Level Web Development Project

**Purpose:** Educational demonstration of phishing URL detection techniques.

---

⭐ If you find this project useful, feel free to explore and improve it.

**Stay Alert. Think Before You Click!**
