# AI Resume Analyzer

## About the Project

AI Resume Analyzer is a web application developed to help job seekers understand how well their resumes match a particular job description.

The application uses Python, Flask, and Google Gemini AI to analyze uploaded resumes and provide useful feedback. It helps users identify relevant skills, understand missing keywords, and find areas where their resumes can be improved.

I built this project to explore how AI can be used to solve a real-world problem and make the resume evaluation process easier.

## Live Demo

🔗 https://resume-analyser-q707.onrender.com

## Features

- Upload a resume in PDF format.
- Analyze resume content using Google Gemini AI.
- Compare resume details with a job description.
- Identify relevant skills and missing keywords.
- Get suggestions to improve resume quality.
- Simple and user-friendly interface.

## Technologies Used

- Python
- Flask
- Google Gemini API
- HTML
- CSS
- JavaScript
- Git and GitHub

## Project Structure

```text
Resume-Analyser/
│
├── app.py
├── requirements.txt
├── .gitignore
│
├── templates/
├── static/
│   └── css/
│
└── utils/
```

## How to Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/vu241fa04e82-hub/Resume-Analyser.git
```

**2. Open the project folder**

```bash
cd Resume-Analyser
```

**3. Install the required packages**

```bash
pip install -r requirements.txt
```

**4. Set up your Gemini API key**

Create a `.env` file in the project folder:

```env
GEMINI_API_KEY=your_api_key_here
```

Add your actual Gemini API key in place of the placeholder.

**5. Run the application**

```bash
python app.py
```

Open your browser and visit `http://127.0.0.1:5000`.

## What I Learned

While building this project, I got practical experience working with Flask, integrating an AI API, handling PDF uploads, and connecting the frontend with backend functionality.

It also helped me understand how AI can be integrated into web applications to build useful solutions.

## Developer

Developed as a personal project to explore Python web development and AI integration.

**GitHub Repository:** https://github.com/vu241fa04e82-hub/Resume-Analyser
## Future Improvements

- Improve resume analysis accuracy.
- Add support for more document formats.
- Enhance the user interface.
- Add more detailed resume feedback.
